---
title: Aireplay-ng
aliases:
  - aireplay-ng tool
  - Wireless Injection Tool
tags:
  - wireless
  - aircrack-ng
  - injection
  - tool
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Aireplay-ng

> [!info]+ Key idea
>
> Aireplay-ng injects crafted 802.11 frames. In a lab its main use is a controlled deauthentication to force a client to reconnect and produce a fresh handshake.

## 1. Introduction and purpose

Aireplay-ng is the injection tool of the Aircrack-ng suite, responsible for the only operations in the workflow that actually transmit frames rather than just observe them. It constructs 802.11 frames and writes them to a monitor-mode interface so the driver transmits them, as described in [[Aircrack-ng-Architecture]], which is why a driver that supports capture may still not support this operation. It supports several attack modes, but this series uses it narrowly and safely in every lab: to send a small number of deauthentication frames toward an access point and client you own, causing a controlled reconnect, as described in [[Deauthentication-Linux]].

Injection is a separate capability from capture, so a working monitor-mode interface is necessary but not sufficient. A driver may deliver frames in monitor mode but refuse raw transmission, as described in [[Driver-Compatibility]]. Airing injection requires an adapter that supports it and the right driver, so capability checks come before any command. The tool never recovers keys and never reads data; it only affects the radio link to generate traffic that a separate capture tool records for later analysis.

> [!warning]+ Authorized lab only
>
> Inject frames only toward an access point and clients you own in an isolated lab. Never inject toward third-party networks. Use the smallest frame count that achieves the goal, and keep transmit power low.

## 2. History and project status

Aireplay-ng was created to generate traffic for WEP key recovery, where more frames meant faster collection of the initialization vectors needed for that obsolete attack. As WPA and WPA2 replaced WEP, its role shifted to forcing reconnections so that a fresh four-way handshake could be captured. It remains part of the maintained suite, and this note assumes Aircrack-ng 1.7.x. The attack modes and option names should be confirmed with the tool's help output.

The tool's power to affect a live network is why the ethical boundary matters more here than for the passive tools in the suite. The same frame that triggers a useful reconnect in a lab is a denial-of-service attack against a real network. The distinction is authorization, and this series always assumes owned equipment, an isolated lab, dummy credentials, and the smallest effective frame count. The defense against the technique, management frame protection, is described in [[Wireless-Defense-Linux]] and [[Deauthentication-Linux]].

## 3. Syntax and important options

The deauthentication mode is the one used in this domain.

```bash
# Send five deauthentication frames to one lab client
sudo aireplay-ng --deauth 5 -a 00:11:22:33:44:55 -c CLIENT_MAC wlan0mon

# Send a broadcast deauthentication to all clients on the lab AP
sudo aireplay-ng --deauth 5 -a 00:11:22:33:44:55 wlan0mon
```

The `--deauth` option takes the number of frames to send. The `-a` option is the access point's BSSID, and `-c` is the client's MAC address. Both must come from your own lab, as reported by airodump-ng, described in [[Airodump-ng]]. Omitting `-c` sends a broadcast frame, which affects every client associated with the access point and should be used only if you own all of them.

Aireplay-ng supports other modes, such as fake authentication and ARP request replay, which were used for WEP-era traffic generation and appear in many older tutorials. These are of historical interest, tied to deprecated WEP, and are not needed for the WPA2 workflow in this series. Knowing they exist prevents confusion when reading older tutorials, but using them is unnecessary and outside the lab scope here.

Privileges are required to transmit raw frames, so use `sudo` for every injection command in the lab. The interface must be in monitor mode, as described in [[Monitor-Mode]], and it must support injection on that driver, as described in [[Driver-Compatibility]].

### 3.1 Option summary

| Option | Purpose |
|---|---|
| `--deauth N` | Send N deauthentication frames |
| `-a ADDRESS` | Access point BSSID |
| `-c ADDRESS` | Target client MAC address |
| `-e SSID` | Specify the network name in some modes |

Exact options vary by version and some older tutorials use syntax from deprecated releases; confirm with `aireplay-ng --help` and record the version used in the lab notes. Output is not reproduced here because it depends on hardware and driver behaviour in each lab.

## 4. Internal working

Aireplay-ng builds a deauthentication frame with the Frame Control type and subtype described in [[Wireless-Frames]], and the receiver's reaction is explained in [[Deauthentication-Linux]]. It sets the transmitter address to the access point's BSSID and the receiver address to the client's MAC address, so the client believes the access point sent the frame. It computes the Frame Check Sequence, which the client accepts as valid because the check detects corruption, not forgery, as described in [[Management-Frames]]. The client then disconnects, clears its state, and begins the association process again from the start.

```mermaid
flowchart TD
    BUILD["Build forged deauthentication frame"] --> WRITE["Write frame to monitor interface"]
    WRITE --> DRIVER["Driver transmits if injection supported"]
    DRIVER --> CLIENT["Client accepts frame and disconnects"]
    CLIENT --> RECONNECT["Reassociation and new handshake"]
    RECONNECT --> CAPTURE["Airodump-ng records new EAPOL frames"]
```

The diagram shows the chain from frame construction to a new handshake in the capture. The purpose of the injection is the last step, not the disruption itself, which is why the lab uses the minimum frame count necessary to produce a fresh handshake. Understanding this keeps the lab focused on learning rather than on causing a denial of service.

The tool waits for acknowledgements in some modes, which is how it decides whether an injected frame was actually transmitted and received by the target. A driver that does not support injection will report waiting or failure, as described in [[Monitor-Mode-Problems]], and no amount of configuration in the tool will change that hardware limitation. Confirming injection on your own access point before a lab avoids wasted time and misplaced troubleshooting.

### 4.1 Count and timing

A small frame count, such as five, is usually enough to trigger a reconnect on a client that is actively associated and awake at the time. A large count extends the denial of service without adding any useful information. In a lab the smallest effective count is the correct choice, both for ethics and for keeping the exercise contained. Observe the client and stop as soon as a new handshake is captured.

## 5. Practical: a controlled reconnect

The following sequence assumes an owned access point, an associated client, and a monitor-mode injection adapter. Airodump-ng should be running in a separate terminal with a capture file, as described in [[Airodump-ng]].

```bash
# Confirm the client is associated with the lab access point
iw dev wlan0 link

# Send a small number of directed deauthentication frames
sudo aireplay-ng --deauth 5 -a 00:11:22:33:44:55 -c CLIENT_MAC wlan0mon

# Verify a new handshake appeared in the capture
tshark -r lab_capture-01.cap -Y 'eapol' -T fields -e frame.number -e frame.time_relative
```

Replace the sample addresses with values from your own lab, which you recorded during the survey. A fresh set of EAPOL frames after the deauthentication confirms that the client reconnected. Compare the nonces with the earlier handshake to confirm they are different, as described in [[Four-Way-Handshake]]. Record the output you actually observe in the lab; do not invent it.

If the client does not reconnect, check the injection capability, the BSSID, the client address, and whether the client is in power-save mode, as described in [[Wireless-Interface-Inspection]] and [[Managed-Mode]]. Work through these causes one at a time and record what each check actually shows. Work through these causes in order rather than increasing the frame count.

> [!tip+] Verify the result, not the command
>
> A command that returns without an error does not prove injection worked. Confirm by observing the deauthentication frames and the new handshake in the capture, because a driver can accept a write and still fail to transmit.

## 6. Security analysis

Aireplay-ng affects availability. A forged deauthentication disconnects a client, and a sustained flood can deny service to a network, as described in [[Deauthentication-Linux]]. It does not reveal encryption keys and does not by itself compromise confidentiality. Its role in the workflow is to create a handshake for passive capture, not to break security directly.

The mitigation is management frame protection, described in [[Wireless-Defense-Linux]]. When a client and access point negotiate it, forged teardown frames fail integrity checks and are ignored. In a lab you can verify this by enabling the feature and repeating the injection, as described in [[Deauthentication-Linux]]. The frames still appear in the capture, which is a useful detection signal even when the attack fails.

Detection of injection relies on monitoring for deauthentication frames from unexpected sources or at abnormal rates, compared against a documented baseline, as described in [[Wireless-Monitoring]]. A single frame is normal, so the baseline matters. Keep the lab contained so that any frames you transmit cannot reach a third party, which means reducing transmit power and confirming the physical area before sending anything.

## 7. Advanced: acknowledging injection and driver behaviour

Many injection modes depend on receiving an acknowledgement from the access point, which confirms that the frame was transmitted and received. A driver that cannot inject will not produce the expected acknowledgement pattern, and the tool may report that it is waiting. Understanding this helps distinguish a driver problem from a targeting problem, as described in [[Driver-Compatibility]].

Radiotap metadata in the capture can confirm that a frame was sent by your adapter, because the signal strength and data rate match a local transmitter. Comparing these values with those of the real access point helps attribute frames in the capture, as described in [[Capture-Analysis]]. This is especially useful when several devices are active in the lab.

For automation, a script can run a small deauthentication, wait briefly, and then use tshark to check for new EAPOL frames. It should stop immediately when the handshake is confirmed and never increase the count automatically. Such a script belongs in a lab and should include a clear guard that the target BSSID matches the expected lab value. Label educational scripts as such and keep them under version control with the lab notes.

## 8. A complete injection lab exercise

The learner begins with a baseline capture from an owned access point and an associated client, as described in [[Airodump-ng]], with airodump-ng left running in a separate terminal. The capture contains beacons, data frames, and one complete handshake from the client's initial association, providing a baseline to compare with what follows. The learner records the client's MAC address and the access point's BSSID from the display. These values are copied exactly into the injection command, because a typo would target either nothing or a device that is not part of the lab.

With the capture still running, the learner sends five directed deauthentication frames using `--deauth 5`, `-a` for the access point, and `-c` for the client. The learner watches the capture for deauthentication frames from the expected BSSID and for the client's subsequent authentication and association exchange, which should follow within a second or two. A new set of four EAPOL frames confirms a fresh handshake, and the learner compares the nonces with the first handshake to confirm they differ. This comparison demonstrates that each session derives new keys even with the same password, as described in [[Four-Way-Handshake]].

The learner then repeats the test with management frame protection enabled on the owned access point if the hardware supports it, confirming the capability from the beacon first. The forged frames still appear in the capture, but the client should ignore them and remain connected throughout the test. This result shows the value of the defense, described in [[Wireless-Defense-Linux]]. The lab ends by restoring the original configuration, confirming the client is associated with the expected BSSID, and recording the commands, frame counts, and observed results in the lab notes. No output is invented, and every credential remains a dummy value throughout the exercise.

This exercise teaches three things at once: how injection produces a frame, how the client reacts, and how a defensive control changes the outcome, all within a lab you control. That combination is the reason the vault treats offensive and defensive learning as a single activity.

## 9. Injection and frame attribution

A capture taken during injection contains frames from multiple transmitters: the access point, the client, and the injection adapter, all on the same channel. Distinguishing them is important for analysis. The source MAC address identifies the claimed transmitter, but a forged frame carries the access point's address, so the address alone is not proof of origin. Radiotap signal strength and data rate provide the additional clue, because a locally transmitted frame is usually much stronger than one from the real access point, as described in [[Capture-Analysis]].

A sequence number is another clue. The real access point increments sequence numbers across its frames, as described in [[Wireless-Frames]]. An injected frame built by a tool may use a sequence number that does not fit the expected progression. Comparing sequence numbers around the deauthentication frame can reveal that it was crafted. This is a detection signal that a monitoring system can use, as described in [[Wireless-Monitoring]].

Because a forged deauthentication frame has a valid Frame Check Sequence, the receiver cannot reject it on that basis. The Frame Check Sequence detects corruption, not forgery, as described in [[Wireless-Frames]]. Only cryptographic integrity, such as management frame protection, prevents acceptance. This distinction is a core lesson of the deauthentication topic and is worth stating explicitly in a lab report.

## 10. Common mistakes

A common mistake is using a large deauthentication count. It adds no information and extends the disruption unnecessarily.

Another mistake is targeting the wrong BSSID or client because the values were copied from a survey without checking. Confirm both from your own lab before injecting.

A third mistake is assuming injection works because capture works. They are separate driver capabilities and must be verified independently, as described in [[Driver-Compatibility]].

A fourth and important mistake is injecting at high transmit power in a lab. A high-power signal can reach well beyond the lab, so keep power low and confirm the physical area before transmitting.

## References

- Aircrack-ng Documentation, "Aireplay-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=aireplay-ng. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Supported cards" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=compatibility_drivers. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11w-2009. https://standards.ieee.org/ieee/802.11/4449/. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
