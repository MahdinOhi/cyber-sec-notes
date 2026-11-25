---
title: Capture Quality
aliases:
  - Wireless Capture Quality
  - Handshake Capture Verification
tags:
  - wireless
  - aircrack-ng
  - pcap
  - evidence
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Capture Quality

> [!info]+ Key idea
>
> A capture is useful only if it contains the right frames, from the right network, with enough completeness to support a conclusion. Tool status messages are hints; field-level verification is evidence.

## 1. Fundamentals

Wireless capture is affected by radio conditions, driver behaviour, channel settings, and timing. A file may be large yet useless if it contains the wrong channel, a truncated handshake, or frames from several networks mixed together. Capture quality is the discipline of checking that the file supports the claim you intend to make.

Three questions drive the check:

1. Did the capture record the intended BSSID and channel?
2. Does it contain a complete four-way handshake, as described in [[Handshake-Concepts]]?
3. Are the frames intact and correctly decoded?

> [!warning]+ Authorized lab only
>
> Analyse only captures made in your own lab or prepared with generated credentials. A handshake capture contains material derived from a network password and must be handled as sensitive data.

## 2. Signal and radio conditions

A weak signal produces missing or corrupted frames. Factors include distance from the access point, antenna orientation, interference from other devices, and channel congestion. The 2.4 GHz band is especially crowded, as described in [[2.4-GHz-Linux]].

Indicators of poor radio quality:

- `airodump-ng` shows low values in the `PWR` column for the target network.
- Beacon frames are present but data frames from clients are rare.
- The capture contains many corrupted frames reported by Wireshark.
- Repeated attempts never produce a complete handshake.

Corrections in a lab: move the adapter closer, use a fixed channel on the access point, reduce interference, and ensure the client is actively associated and generating traffic. [[Airodump-ng]] explains channel selection and display fields.

## 3. Verifying the BSSID and SSID

```bash
# Beacon frames from the capture
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e frame.time_relative -e wlan.bssid -e wlan.ssid -e wlan.rsn.akms.type
```

This query shows which networks announced themselves. Confirm that the lab access point's BSSID is present and that the SSID matches the expected lab value. Multiple SSIDs or BSSIDs are common in real environments; in a controlled lab they usually indicate a misconfigured capture or an adjacent access point. [[BSSID-and-Client-Analysis]] covers the interpretation of these fields in detail.

## 4. Verifying the handshake

```bash
# EAPOL key frames with nonces
tshark -r lab_capture-01.cap -Y 'eapol' \
  -T fields -e frame.number -e frame.time_relative \
  -e wlan.sa -e wlan.da -e wlan.eapol.key.nonce -e wlan.eapol.key.key_info
```

A complete WPA2 exchange normally shows four EAPOL key frames between the same client and access point, with distinct nonces in messages 1 and 2 and a matching sequence, as described in [[Four-Way-Handshake]]. Quality problems include:

- fewer than four frames;
- four frames from different stations;
- a capture that starts after message 1;
- duplicate retransmissions mistaken for distinct messages;
- frames that Wireshark flags as malformed.

A handshake reported by a capture tool but not visible in tshark should be treated as absent. [[Capture-Analysis]] gives a fuller field-level procedure.

## 5. Frame integrity and decoding

Wireshark'sExpert Info and protocol warnings help detect decoding problems. Useful checks include:

```bash
# Frames with checksum or decode issues
tshark -r lab_capture-01.cap -Y 'wlan.fcs_bad || _ws.malformed' \
  -T fields -e frame.number -e wlan.fc.type_subtype
```

Field names vary by Wireshark version, so verify against the installed Display Filter Reference. A small number of bad frames is normal in wireless captures; a large proportion suggests radio problems, an incompatible adapter, or a corrupted file.

Check the capture file itself:

```bash
capinfos lab_capture-01.cap
```

This prints the file format, number of packets, duration, and packet size statistics. A capture with an implausibly short duration relative to the exercise is a sign that monitoring started too late.

## 6. Quality checklist

| Check | Pass condition | If it fails |
|---|---|---|
| Interface mode | `iw dev` shows monitor | See [[Monitor-Mode-Problems]] |
| Channel | Matches lab AP | Reconfigure monitor channel |
| BSSID present | Beacons show expected BSSID | Recapture with [[Airodump-ng]] |
| SSID present | Matches lab network | Check capture scope |
| EAPOL frames | Four complete messages | Recapture handshake |
| Frame errors | Low proportion | Improve radio conditions |
| File readable | `capinfos` and `tshark` succeed | Recapture or repair |

## 7. Security analysis

For auditors, capture quality is an evidence issue. A conclusion such as "the passphrase was recovered" requires a proven handshake and a documented test. Without those, the claim is unsupported. Reports should record the capture file name, BSSID, channel, frame counts, and the commands used to verify them.

For defenders, the same checks support investigation. A capture containing many deauthentication frames, as described in [[Deauthentication-Linux]], may indicate an attempt to force clients to re-associate and produce fresh handshakes. Monitoring for these patterns is described in [[Wireless-Monitoring]].

## 8. Troubleshooting

| Symptom | Likely cause | Correction |
|---|---|---|
| Large file, no handshake | Capture ran before client associated | Start capture before connecting the lab client |
| Handshake reported but not visible | Tool heuristic or different BSSID | Verify with tshark and `-b` selection |
| Many malformed frames | Signal or driver issue | Improve radio and check [[Driver-Compatibility]] |
| Multiple networks in file | Monitor channel or location too broad | Filter by BSSID in analysis and recapture in lab |
| `capinfos` reports very short duration | Monitoring started too late | Restart capture earlier in the association sequence |

## 9. Advanced topics

Wireless captures can contain both 2.4 GHz and 5 GHz frames if the adapter supports both and the channel setting changes during capture. Mixing bands complicates analysis because beacon and data frames may refer to different radios. Use a fixed channel for lab exercises and record it in the report.

Another advanced consideration is encryption of management frames. With PMF required, as described in [[Protected-Management-Frames]], forged deauthentication is rejected, so the easiest way to produce a fresh handshake in a lab is simply to disconnect and reconnect the client rather than injecting frames.

## 10. Summary

Capture quality means verifying the file itself: correct channel and BSSID, complete handshake, low error rate, and readable format. Use `tshark`, `capinfos`, and field-level analysis rather than trusting tool summaries. Poor quality is a reason to recapture, not to reinterpret a negative result.

## Knowledge check

1. Which field confirms the network that produced a handshake?
2. Why is a reported handshake not sufficient evidence?
3. What does `capinfos` add to the verification process?

## Related notes

- [[Airodump-ng]]
- [[Handshake-Concepts]]
- [[Capture-Analysis]]
- [[BSSID-and-Client-Analysis]]
- [[Packet-Capture-Wireless]]
- [[Troubleshooting-Aircrack]]

## References

- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-25.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark, current. Accessed 2026-11-25.
- [`capinfos(1)` man page](https://www.wireshark.org/docs/man-pages/capinfos.html) — Wireshark, current. Accessed 2026-11-25.
- [Aircrack-ng Documentation](https://www.aircrack-ng.org/) — Aircrack-ng project, current. Accessed 2026-11-25.
- [IEEE 802.11-2020 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2020. Accessed 2026-11-25.
