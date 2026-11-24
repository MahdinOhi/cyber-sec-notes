---
title: Deauthentication on Linux
aliases:
  - WiFi Deauthentication
  - Deauth Attack
tags:
  - wireless
  - threats
  - deauthentication
  - defense
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Deauthentication on Linux

> [!info]+ Key idea
>
> Deauthentication is a denial-of-service technique that sends forged teardown frames to disconnect clients. It works because the original 802.11 standard does not authenticate those frames, and it is also used in labs to force a fresh handshake for capture.

## 1. Fundamentals: what deauthentication is

Deauthentication is the process of ending the authentication state between a client and an access point, forcing the client to start the connection process again. In normal operation, a client or access point sends a deauthentication frame when it is leaving the network or when a session ends, described in [[Management-Frames]]. The frame carries a reason code explaining the cause. Because the original 802.11 standard does not authenticate these frames, an attacker can forge one that appears to come from the legitimate access point, and the client will accept it and disconnect.

The attacker repeats the frame to keep the client off the network, producing a denial of service. The attack requires only an injection-capable wireless adapter, described in [[Monitor-Mode]], and a tool such as Aireplay-ng, described in [[Aireplay-ng]]. It does not require knowing the network key. This makes it cheap and attractive, and it is one of the most common wireless attacks.

Deauthentication also has a legitimate lab use. Because each reconnect produces a fresh four-way handshake, an auditor can use a controlled deauthentication against their own access point to capture a handshake, as described in [[Handshake-Concepts]]. This dual role is why the technique is taught carefully: the same frames that help an audit can disrupt real users.

> [!warning]+ Authorized lab only
>
> Send deauthentication frames only toward an access point and clients you own in an isolated lab. Never deauthenticate third-party networks or clients. This is both unethical and illegal in many places.

## 2. History and the standard's design choice

Deauthentication attacks have been known since the early days of WiFi. The underlying issue is a design choice in the original 802.11 standard: management frames were sent in the clear and unauthenticated, because security was minimal at the time. When WPA and WPA2 added encryption, they protected data frames but not management frames, so the problem remained. The IEEE 802.11w amendment later added protection for a subset of management frames, including deauthentication and disassociation, but adoption has been uneven because it requires both sides to support and negotiate it.

The history matters because it explains why the attack still works on many networks. A modern access point with WPA3 and management frame protection enabled rejects forged teardown frames; an older network without it accepts them. The defense section below depends on this distinction. The protocol generations are covered in [[WPA-Linux]], [[WPA2-Linux]], and [[WPA3-Linux]].

A related frame, disassociation, breaks only the association state while leaving authentication intact. Deauthentication is more disruptive because it returns the client to the unauthenticated state, forcing a full reconnect. Both are unauthenticated in the original standard, and both can be forged, but deauthentication is the common tool.

## 3. Technical internals: the forged frame

A deauthentication frame is a management frame with type 00 and subtype 1100, as listed in [[Wireless-Frames]]. It contains a reason code in its body. To forge it, an attacker constructs a frame whose transmitter address is the legitimate access point's BSSID and whose receiver address is the target client. The client believes the access point sent it and disconnects. The attacker can also broadcast a deauthentication frame to all clients by using a broadcast receiver address.

```mermaid
flowchart TD
    A["Attacker with injection adapter"] -->|"Forged frame source equals AP BSSID"| C["Victim client"]
    C -->|"Disconnects and retries"| R["Reassociation and new handshake"]
```

The diagram shows the essential sequence. The forged frame appears to come from the access point, the client disconnects, and a reconnect follows. In a lab the reconnect gives the auditor a fresh handshake to capture. In an attack the cycle repeats, denying service.

The Frame Check Sequence, described in [[Wireless-Frames]], is recomputed by the attacker, so it does not prevent forgery. It only detects accidental corruption. The integrity protection added by 802.11w is cryptographic and cannot be forged without the keys, which is why it is effective.

### 3.1 Reason codes

Reason codes are one-byte values defined by the standard, as summarised in [[Management-Frames]]. Common values include unspecified reason, previous authentication no longer valid, and sending station leaving the network. An attacker often uses a generic code because the client does not verify the cause. In a capture, a flood of deauthentication frames with the same code and source address is a clear pattern. A legitimate access point also sends these frames, so the source and rate matter more than the code alone.

### 3.2 Broadcast versus directed frames

A directed deauthentication targets one client and is less disruptive to others. A broadcast deauthentication targets all clients associated with the access point and can disconnect an entire network. In a lab, a directed frame is usually enough to produce one handshake with one client, which keeps the exercise contained. Broadcast frames should be used only when you own every client in the lab. The difference is visible in the receiver address field of the captured frame.

## 4. Practical: a controlled lab demonstration

The following steps assume an owned access point, a client you control, and a monitor-mode injection adapter prepared as described in [[Airmon-ng]]. They are intended for an isolated lab only.

```bash
# Start a capture on the lab BSSID and channel
sudo airodump-ng wlan0mon --bssid 00:11:22:33:44:55 -c 6 -w deauth_lab
```

Replace the sample BSSID with your own access point's address. Record the client's MAC address from the airodump-ng display, which is described in [[Airodump-ng]].

```bash
# Send a small number of deauthentication frames to one lab client
sudo aireplay-ng --deauth 5 -a 00:11:22:33:44:55 -c CLIENT_MAC wlan0mon
```

The `--deauth` option takes a count of frames. The `-a` option is the access point's BSSID, and `-c` is the client's address. These must be values from your own lab. A small count is enough to trigger a reconnect in a controlled exercise. The tool's output depends on the version and hardware and is not reproduced here; record what you actually observe. See [[Aireplay-ng]] for the option details and [[Driver-Compatibility]] for why injection may fail.

```bash
# Confirm a new handshake appeared after the deauthentication
tshark -r deauth_lab-01.cap -Y 'eapol' -T fields -e frame.number -e frame.time_relative
```

A new set of EAPOL frames after the deauthentication confirms that the client reconnected and produced a fresh handshake. Verify the nonces differ from the earlier handshake, as described in [[Four-Way-Handshake]].

> [!tip]+ Keep the count low
>
> Use the smallest frame count that produces a reconnect. A large count is unnecessary for learning and increases the chance of disrupting equipment beyond your lab.

## 5. Security analysis: impact, detection, and mitigation

The impact of deauthentication is denial of service. A sustained attack keeps clients disconnected indefinitely. It can also be a precursor to handshake capture, because each reconnect provides a new exchange for offline password testing, as described in [[Wordlist-Based-Auditing]]. The attack does not reveal the key by itself, so its direct impact is availability rather than confidentiality.

Detection is based on the frame pattern. A monitoring station compares observed deauthentication frames with a baseline, as described in [[Wireless-Monitoring]]. Indicators include a high frame rate, a source address that does not match the expected access point, a broadcast receiver when only one client is active, and reason codes that are unusual for normal operation. A single frame is normal; a flood is not. The distinction is explained in [[Management-Frames]].

The primary mitigation is management frame protection, also called 802.11w, described in [[Wireless-Defense-Linux]]. When both access point and client negotiate it, forged teardown frames fail integrity checks and are discarded. It must be set to required rather than merely capable to prevent downgrade. Legacy clients may not support it, which creates a reason to replace them. Where protection cannot be used, physical containment and monitoring reduce exposure.

## 6. Advanced: protection negotiation and limitations

Management frame protection uses the RSN information element to advertise two flags: capable and required. Capable means the device supports protection but will associate without it if the other side does not. Required means the device refuses to associate unless protection is used. In a lab you can read these flags from beacons with tshark, as described in [[Wireless-Encryption-Linux]]. A network that advertises only capable is exposed to downgrade, because a client can be steered to an association without protection.

The protection does not encrypt management frames; it adds integrity and replay protection. An observer can still read them, so privacy is unchanged. It also does not protect every management frame; beacons and probe frames are not covered. These limits are important to state accurately. A network with protection enabled is much more resistant to deauthentication but is not invisible to passive listeners. See [[Management-Frames]] for the frame types.

A related limitation is client support. A single legacy device that cannot negotiate protection may force the network to operate without it if the setting is merely capable. An inventory of clients is therefore part of the defense. In an owned lab you can test the behaviour by connecting a client that does not support protection and observing whether association succeeds. Restore the required setting afterwards so the lab reflects a secure configuration.

For automation, a monitoring script can count deauthentication frames per source address over a time window and flag values above a threshold set from the lab baseline. Validate the frame fields before counting and treat the threshold as environment-specific. A report should describe the observed pattern and the expected baseline, not just the raw count. This evidence-based approach is part of the monitoring workflow in [[Wireless-Monitoring]].

## 7. Worked lab scenario

Configure your lab access point with WPA2 and connect one client. Capture a baseline and confirm that deauthentication frames are rare or absent. Send a small number of directed deauthentication frames to the client and observe the resulting teardown and reconnect frames in the capture. Verify that a new handshake appeared and that its nonces differ. Then enable management frame protection if your hardware supports it, confirm the capability in the RSN element, and repeat the deauthentication. Observe whether the client stays connected. Record the commands, frame counts, and observed results without inventing output. All equipment and clients must be your own, with low transmit power and dummy credentials.

## 8. Reading a capture after a deauthentication

A capture taken during a deauthentication exercise has a recognisable shape. Before the attack, you see steady beacons and data frames from the client. At the attack moment, one or more deauthentication frames appear with the access point's BSSID as the source and the client's address as the receiver. The client then sends a probe or authentication request, followed by association, and a fresh four-way handshake. After that, encrypted data frames resume. Reading this sequence frame by frame confirms the cause and effect rather than relying on the tool's status message.

The reason code in the deauthentication frame is worth noting but not over-interpreting. Attack tools often use a generic value because the client does not check it. A legitimate access point may use a specific value when a client leaves. In an analysis report, record the code alongside the source address, the frame count, and the timing. This combination supports a conclusion far better than the code alone. See [[Capture-Analysis]] for the analysis workflow.

If management frame protection is active, the forged frames still appear in the capture but the client ignores them. This is a useful observation: detection can be based on the presence of unexpected frames even when the attack is unsuccessful. A monitoring system that logs such attempts provides evidence of hostile activity without the client being disrupted. This is one of the practical benefits of management frame protection beyond availability.

Verification after the lab is important. Confirm that the client is associated with the expected BSSID, that the security suite is unchanged, and that the capture file contains the frames you intended to record. Remove any temporary configuration and restore the baseline. These steps close the exercise and leave the lab in a known state, which is part of the cleanup discipline required for every lab in this vault.

## 9. Deauthentication in the wider attack chain

Deauthentication is rarely the final goal. It is often the first step in a chain. An attacker disconnects a client to force a new handshake, captures that handshake passively, then tests password guesses offline as described in [[Wordlist-Based-Auditing]]. If the password is recovered, the attacker can join the network or set up an evil twin, described in [[Evil-Twin-Linux]]. Understanding the chain shows where to place defenses: a strong password breaks the recovery step, management frame protection breaks the forced reconnect, and enterprise authentication removes the shared key entirely.

The same technique can support a denial-of-service goal without any follow-up. In that case the defender's response is purely about availability: enable protection, monitor for floods, and reduce the signal footprint. The impact is different from a confidentiality breach, so an incident response should not treat all deauthentication events as credential compromise. A report should distinguish an attempt to disrupt from an attempt to capture, based on what followed the teardown frames.

For an auditor, the ethical boundary is clear. Forcing a reconnect on your own lab is acceptable and useful. Doing it to a network you do not own is an attack, regardless of how small the frame count is. This note and the Aircrack-ng notes that use the technique always assume an owned access point and clients, with low transmit power and dummy credentials. See [[Aircrack-ng-Overview]] for the tool context and [[Wireless-Defense-Linux]] for the remediation side.

## 10. Common mistakes

A common mistake is treating any deauthentication frame as an attack. Access points send them legitimately, so look for unusual source addresses and rates.

Another mistake is assuming WPA2 encryption prevents the attack. It does not; management frames are not encrypted by WPA2 without 802.11w.

A third mistake is using a large frame count in a lab. A small count is sufficient and keeps the exercise controlled.

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11w-2009. https://standards.ieee.org/ieee/802.11/4449/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Aireplay-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=aireplay-ng. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi Protected Access 3" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa3. Accessed 2026-11-25.
