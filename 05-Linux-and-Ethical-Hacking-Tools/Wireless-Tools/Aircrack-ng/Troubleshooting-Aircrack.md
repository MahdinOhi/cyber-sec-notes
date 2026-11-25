---
title: Troubleshooting Aircrack-ng
aliases:
  - Aircrack-ng Troubleshooting
  - Wireless Audit Troubleshooting
tags:
  - wireless
  - aircrack-ng
  - troubleshooting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Troubleshooting Aircrack-ng

> [!info]+ Key idea
>
> Most Aircrack-ng failures are capture problems, driver problems, or scope mistakes rather than algorithm failures. A structured workflow checks the interface, the capture, the handshake, and only then the password test.

## 1. Fundamentals: a layered diagnostic approach

The Aircrack-ng suite is a pipeline: a compatible wireless interface captures frames, monitoring mode exposes raw 802.11 frames, `airodump-ng` writes a capture file, and `aircrack-ng` tests the captured handshake. A failure at any stage invalidates later stages. Troubleshooting therefore proceeds from the bottom up.

1. Is the interface present and in monitor mode?
2. Is the correct channel and regulatory domain set?
3. Are frames being captured for the intended BSSID?
4. Does the capture contain a complete four-way handshake?
5. Is the wordlist and BSSID selection correct?

> [!warning]+ Authorized lab only
>
> All troubleshooting steps assume an owned adapter and an owned access point or prepared capture. Never change the mode or transmit on an adapter operating in a network you do not control.

## 2. Interface and monitor-mode failures

Monitor mode problems are covered in detail in [[Monitor-Mode-Problems]]; this note gives the decision path. First list interfaces:

```bash
# Show wireless interfaces and their modes
iw dev

# Show physical capabilities including supported bands
iw phy phy0 info | head -60
```

Expected output includes an `Interface` section with `type managed` or `type monitor`. If no interface appears, check that the adapter is connected and recognised:

```bash
lsusb
dmesg | tail -40
```

Common causes:

- the adapter is a USB device that was not passed through to the VM;
- the driver is missing or the wrong module is loaded;
- the chipset does not support monitor mode or injection;
- a network manager restarted the interface in managed mode.

The recovery sequence for a lab adapter:

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up
```

Verify with `iw dev` that `type monitor` appears. If the command fails, consult [[Driver-Compatibility]] and [[Monitor-Mode-Problems]].

## 3. Capture failures

If monitor mode works but no frames appear, check the channel and regulatory domain:

```bash
sudo iw reg get
sudo iw dev wlan0 set channel 6
sudo airodump-ng wlan0
```

A mismatch between the access point's channel and the monitoring channel produces an apparently empty capture. The lab access point should be configured to a fixed channel during exercises. Scanning behaviour such as channel hopping in `airodump-ng` is described in [[Airodump-ng]].

| Symptom | Likely cause | Correction |
|---|---|---|
| No networks listed | Wrong channel, antenna disconnected, adapter too far | Fix channel, check cabling, move closer |
| Networks listed but no clients | Lab AP idle | Associate a lab client and generate traffic |
| Very low signal | Distance or antenna | Move closer; see [[Capture-Quality]] |
| Capture file does not grow | Wrong interface name or permissions | Verify with `iw dev` and `ls -l` on the output file |

## 4. Handshake problems

If `airodump-ng` reports a handshake but `aircrack-ng` does not accept it, treat the report as a hint, not evidence. [[Capture-Analysis]] demonstrates tshark queries for EAPOL frames. A quick check:

```bash
tshark -r lab_capture-01.cap -Y 'eapol' -T fields -e frame.number -e wlan.eapol.key.key_info
```

Four EAPOL key frames with distinct nonces and the expected BSSID are normally required for WPA2. Fewer frames, frames from different clients, or a capture that starts mid-exchange are common causes of failure. Recapture before changing any password-related settings.

A deauthentication frame can force a client to re-associate and produce a fresh handshake, as described in [[Deauthentication-Linux]]. Use it only against your own lab equipment, and prefer simply reconnecting a lab client during a teaching exercise.

## 5. Password test failures

Once the capture is confirmed, check the test invocation described in [[Wordlist-Based-Auditing]]:

- `-w` points to an existing, readable wordlist.
- `-b` matches the lab access point's BSSID exactly.
- The capture file path is correct.
- The wordlist contains the lab passphrase.

```bash
# Verify the wordlist contains the expected generated password
grep -n 'lab-pass-2026' lab_words.txt

# Run with explicit BSSID and mode
aircrack-ng -a 2 -w lab_words.txt -b 00:11:22:33:44:55 lab_capture-01.cap
```

`-a 2` restricts the test to WPA mode. A `KEY FOUND!` result confirms only that the password was in the list; see [[WPA2-Security]] for the correct interpretation.

## 6. Error messages and meanings

| Message fragment | Meaning | Action |
|---|---|---|
| `Interface down` / `Could not configure` | Interface not up or no permission | Bring up as root and verify with `iw dev` |
| `mon0` missing | Older naming or tool version difference | Use `iw dev` to find the actual monitor interface name |
| `No valid WPA handshakes found` | Capture lacks a complete usable exchange | Recapture and verify with [[Capture-Analysis]] |
| `Please specify a wordlist` | Missing `-w` | Supply a readable list |
| `Failed to open file` | Path or permission error | Check `ls -l` and use absolute paths |
| `Device or resource busy` | Another process holds the interface | Stop network manager or conflicting capture process |

## 7. Defensive perspective

Many of these failures correspond to observable attacker behaviour. Repeated monitor-mode changes, interface resets, and channel switching are visible in host logs on a compromised machine. Deauthentication bursts and unusual probe activity are visible in a wireless monitor, as described in [[Wireless-Monitoring]]. Defenders who understand the tooling can build better detections for it.

## 8. Advanced topics

Some failures are version-specific. Aircrack-ng releases differ in OpenCL support, interface naming, and option spelling. Always check:

```bash
aircrack-ng --help
airmon-ng --help
airodump-ng --help
```

Record the installed version in a lab report. Reproducibility requires knowing both the tool version and the adapter chipset. When a step fails on one machine but works on another, compare `iw phy` output and driver versions before assuming a procedural error.

## 9. Summary

Troubleshoot in layers: interface, monitor mode, channel, capture, handshake, then wordlist and BSSID selection. Verify each layer with an independent command. Most failures are environmental, not cryptographic. Keep all work inside an owned lab and use the failure itself as a defensive teaching point.

## Knowledge check

1. Why check monitor mode before examining the password test?
2. What does `No valid WPA handshakes found` actually mean?
3. Which commands independently verify an interface's mode and capabilities?

## Related notes

- [[Monitor-Mode-Problems]]
- [[Driver-Compatibility]]
- [[Capture-Quality]]
- [[Airodump-ng]]
- [[Wordlist-Based-Auditing]]
- [[Capture-Analysis]]

## References

- [Aircrack-ng Documentation](https://www.aircrack-ng.org/) — Aircrack-ng project, current. Accessed 2026-11-25.
- [Aircrack-ng GitHub repository](https://github.com/aircrack-ng/aircrack-ng) — Aircrack-ng project, current. Accessed 2026-11-25.
- [Linux kernel `iw` documentation](https://www.kernel.org/doc/html/latest/networking/cfg80211.html) — Linux Kernel Organization, current. Accessed 2026-11-25.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-25.
- [Kali Linux Aircrack-ng documentation](https://www.kali.org/tools/aircrack-ng/) — Offensive Security, current. Accessed 2026-11-25.
