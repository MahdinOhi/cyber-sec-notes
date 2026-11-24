---
title: WEP on Linux
aliases:
  - Wired Equivalent Privacy
  - WEP Security
tags:
  - wireless
  - security
  - wep
  - deprecated
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# WEP on Linux

> [!info]+ Key idea
>
> WEP was the original 802.11 security protocol and is fundamentally broken. It must never be used, and its study matters because it explains why modern protocols are designed the way they are.

## 1. Fundamentals: what WEP was for

Wired Equivalent Privacy, shortened to WEP, was part of the original 802.11 standard published in 1997. Its goal was to give a wireless network a level of confidentiality similar to a wired network, by encrypting data between a station and an access point. The name describes the intention: make a wireless link as private as a cable. The standard specified a 64-bit key in its original form, later extended to 128-bit and 256-bit variants.

WEP used the RC4 stream cipher. A stream cipher generates a stream of pseudorandom bytes that are combined with the plaintext, typically with an exclusive OR operation, to produce ciphertext. The receiver generates the same stream and reverses the operation. WEP also added a four-byte integrity check called CRC-32, intended to detect changes to a frame. Both choices turned out to be flawed, and the protocol was formally deprecated by the IEEE. It should never be enabled on any network, including a lab, except for a deliberately isolated historical demonstration with no real data.

Studying WEP is still valuable. It is the clearest example of how not to design a security protocol, and it explains the design decisions in WPA and WPA2. Security students learn from WEP because its failures are concrete and well understood: short keys, reused initialization vectors, and a linear integrity check. The successor protocols are covered in [[WPA-Linux]] and [[WPA2-Linux]].

> [!warning]+ Authorized lab only
>
> Any WEP demonstration must use an access point you own, in an isolated lab, with dummy data only. Never attempt to recover keys from a network you do not own, and never use WEP on a real network.

## 2. History and deprecation

WEP was ratified in 1997 and was widely deployed in early WiFi equipment. Within a few years, researchers identified serious weaknesses. In 2001, a well-known analysis showed that the initialization vector space was too small and that keys could be recovered by collecting enough packets. By 2003, the IEEE had approved 802.11i as the replacement framework, and the WiFi Alliance introduced WPA as an interim measure. WPA2 followed in 2004. WEP was formally deprecated, and modern equipment disables it by default or removes support entirely.

The timeline matters because many guides still mention WEP, and some old devices still support it. An auditor may encounter a legacy network that uses it. The correct response is to report it as a critical finding and recommend replacement, not to treat it as a functioning security control. The Aircrack-ng suite historically demonstrated WEP key recovery, and the tool documentation still describes it for completeness, but current practice focuses on WPA2 and WPA3. See [[Aircrack-ng-Overview]].

Legacy WEP also introduced the concept of a shared-key authentication mode, where a challenge-response step used WEP before association. This mode was found to leak information about the key stream and is worse than open authentication with WEP. Modern networks use open authentication at the MAC layer and perform security in the RSN exchange, as described in [[Wireless-Authentication-Linux]].

## 3. Technical internals: how WEP worked

WEP protected the frame body of data frames. It combined a secret key with a three-byte initialization vector, shortened to IV, to produce a per-packet key. The IV was transmitted in the clear in the frame, so the receiver could reconstruct the key stream. The plaintext was combined with the key stream to produce ciphertext, and a CRC-32 checksum was appended as the integrity check.

The design had several fatal flaws. First, a three-byte IV provides only about sixteen million possibilities, and on a busy network the same IV is reused quickly. Because RC4 key streams repeat when the key and IV repeat, an observer who collects enough frames with the same IV can recover the key stream and then the key. Second, RC4 has known biases in its early output, which reduces the amount of data needed. Third, CRC-32 is a linear function, so an attacker who changes a frame can compute a new checksum without knowing the key. This means WEP provides no real integrity protection; it only detects accidental corruption.

WEP keys are entered as either a hexadecimal string or a passphrase that is converted to bytes. A 64-bit key in practice consists of forty secret bits plus twenty-four IV bits, while a 128-bit key has 104 secret bits plus twenty-four IV bits. The advertised key length is therefore misleading, because part of it is the transmitted IV. This is a classic example of a security claim that does not match the implementation.

### 3.1 Initialization vector reuse

IV reuse is the heart of the practical weakness. An attacker in monitor mode collects data frames, each carrying its IV in the clear. When enough frames with repeated IVs are gathered, statistical attacks recover the key. The collection process is passive, so it is difficult to detect. An active attacker can inject frames to speed up collection, which is one of the historic uses of Aireplay-ng. The mechanism is described in [[Aireplay-ng]], and the general capture process in [[Packet-Capture-Wireless]].

### 3.2 Integrity failure

CRC-32 is designed to detect accidental errors, not deliberate modification. Because it is linear, flipping bits in the message changes the checksum in a predictable way. An attacker can modify a frame and adjust the checksum without knowing the key, and the access point will accept it. This breaks the guarantee that frames have not been tampered with. Modern protocols replace CRC with a cryptographic message integrity check, as explained in [[Wireless-Encryption-Linux]].

## 4. Practical: identifying WEP on Linux

You should never deploy WEP. The following commands are for identifying a legacy network in an owned lab or for analysing a prepared capture. They do not enable WEP.

```bash
# Show the security suite of the current association
iw dev wlan0 link

# Survey networks and their privacy settings
sudo airodump-ng wlan0mon
```

Airodump-ng displays a privacy column that indicates the security suite. A network using WEP is labelled accordingly. On a properly configured modern lab, no network should use it. If one appears, confirm whether it is your own legacy device or a neighbour, and do not interact with it.

```bash
# Inspect the privacy and RSN information in beacon frames
tshark -r legacy_capture.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid -e wlan.ssid -e wlan.capability.privacy
```

The capability privacy flag indicates that encryption is used but does not identify which protocol. To identify WEP specifically, look for the absence of an RSN information element and the presence of the old WEP header structure in data frames. A beacon without an RSN element and with privacy set is consistent with WEP or an old WPA configuration, so confirm with the frame body. Do not guess from a single field.

> [!tip]+ Report, do not use
>
> If you discover WEP on a network you are authorized to assess, record the BSSID and report it as a critical weakness. The remediation is to replace the equipment or upgrade its security to WPA2 or WPA3. See [[Wireless-Defense-Linux]].

## 5. Security analysis: why WEP cannot be repaired

WEP's problems are in its design, not in its configuration. A long passphrase does not fix IV reuse or the linear integrity check. Changing keys frequently reduces the window of opportunity but does not remove the flaw. Adding a firewall does not protect the radio link. The only correct response is to replace WEP with a protocol designed around these lessons.

The attack prerequisites are low. An attacker needs a monitor-mode adapter, capture software, and enough traffic. Passive collection is invisible to the victim. Active injection can speed it up but is not always required. The impact is complete loss of confidentiality and integrity, which allows an attacker to read traffic and inject frames. Detection of a WEP network is easy because the protocol is advertised in beacons; detection of the attack itself is hard because passive collection leaves no trace.

Mitigation is straightforward: disable WEP and move to WPA2 or WPA3 with a strong key. Legacy devices that support only WEP should be removed or isolated on a separate network with no access to sensitive resources. This is part of the defense plan in [[Wireless-Defense-Linux]].

## 6. Advanced: lessons carried into modern protocols

WEP taught protocol designers several lessons. Keys must not be reused in a predictable way, so modern protocols derive fresh keys for each session and each frame. Integrity checks must be cryptographic, so modern protocols use a message authentication code rather than CRC. Key exchange must be explicit and authenticated, so modern protocols use a handshake. These lessons are visible in the four-way handshake described in [[Four-Way-Handshake]] and the CCMP construction described in [[Wireless-Encryption-Linux]].

WPA was introduced as an interim replacement that used TKIP, which kept RC4 but added a longer IV, per-frame key mixing, and a real message integrity check. TKIP was a bridge, not a final answer, and it is now deprecated as well. WPA2 replaced it with CCMP based on AES. WPA3 introduced SAE to address weak pre-shared keys. The progression is a direct response to the failures of WEP, and understanding it makes the modern protocols easier to appreciate.

For an analyst, recognising WEP in a capture is mostly an exercise in reading beacon elements and frame headers. A network that advertises no RSN element and uses the old WEP header is a legacy network. In a teaching lab, a prepared capture can be used to demonstrate RC4 key stream reuse without transmitting anything. Such a capture must be generated locally and must contain no real data. Educational reimplementations must be labelled as such and used only in a lab.

Automation is unnecessary for WEP in modern practice because the goal is identification and removal, not key recovery. A script that scans capture files for beacons lacking an RSN element can flag legacy networks for reporting. Validate each candidate manually before reporting, because a beacon without RSN may also be an open network or an old WPA deployment.

## 7. Worked lab scenario

If your lab includes an old access point that can be set to WEP, use it only in an isolated bench setup with no real data. Configure it with a dummy key and a cell of clients you control. Capture beacons and confirm that no RSN information element is present. Capture data frames and note the IV field and the CRC in the body. Then reconfigure the same access point with WPA2 and a strong key, and capture again. Compare the two beacons and the two data frames. This comparison makes the design differences concrete. Restore the secure configuration and retire the legacy mode afterwards. Never connect the legacy access point to a network with real data.

## 8. The RC4 weakness in more detail

RC4 was once widely used because it is simple and fast. Its weakness in WEP is not that the cipher is always broken in every context, but that WEP used it in a way that repeats key streams. When two frames use the same key and the same initialization vector, the same key stream is generated. If an attacker knows the plaintext of one frame, which is often easy because protocols have predictable headers, the key stream can be recovered by combining the ciphertext with the known plaintext. That recovered key stream can then decrypt other frames with the same IV. Collecting enough repeated IVs eventually reveals enough about the underlying key to reconstruct it.

The key scheduling algorithm of RC4 also has biases in its first bytes of output. Research showed that certain bytes of the key stream are correlated with the key more often than chance would suggest. This reduces the number of frames needed for a successful attack, turning a theoretical weakness into a practical one. A busy network can generate the required number of frames quickly. An attacker who cannot wait can inject frames to create more traffic, which is why active tools were developed alongside passive collection.

These details explain why modern protocols avoid both IV reuse and the reuse of a key stream across frames. CCMP derives a fresh key for every frame from the session key and a packet number, and it uses a counter mode construction with a strictly increasing counter. The packet number also provides replay protection, because a receiver discards frames with an old number. WEP had no such mechanism, so a recorded frame could be replayed. The contrast is developed in [[Wireless-Encryption-Linux]] and [[PTK]].

## 9. WEP in an authorized audit

A professional auditor may still encounter WEP on legacy equipment. The correct workflow is to identify it passively, record the BSSID and the observed configuration, and report it. Key recovery is rarely necessary to make the point, because the presence of WEP is itself the finding. If a demonstration is required, it must use an owned access point and a prepared capture with dummy data. The report should state the business impact clearly: an attacker can read and modify traffic and can join the network without proper authorization.

Remediation is not a configuration tweak. The device must support WPA2 or WPA3, or it must be replaced. If replacement is delayed, the legacy device should be isolated on a separate network segment with no access to internal systems and no sensitive traffic. This is a temporary containment measure, not a fix. The auditor should document the exception and a removal date. The broader remediation program is in [[Wireless-Defense-Linux]].

Detection of WEP use on a managed network is a matter of scanning the air with a monitor-mode adapter and checking beacons for the absence of an RSN element. A monitoring system can alert on any beacon that advertises legacy security, because a modern network should never show it. This check is simple and high value, and it belongs in the baseline described in [[Wireless-Monitoring]].

## 10. Common mistakes

A common mistake is assuming a longer WEP key fixes the problem. It does not; the flaws are structural.

Another mistake is treating WEP as acceptable for a low-value network. Any network connected to other systems can be a foothold, so weak security is never acceptable.

A third mistake is confusing WEP with WPA because both can use RC4. WPA with TKIP added key mixing and a real integrity check; WEP did not. See [[WPA-Linux]].

## References

- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-1997. https://standards.ieee.org/ieee/802.11/2264/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Main" and "Aircrack-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=aircrack-ng. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi Protected Access" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-protected-access. Accessed 2026-11-25.
