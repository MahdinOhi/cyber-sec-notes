---
title: Wireless Encryption on Linux
aliases:
  - WiFi Encryption
  - 802.11 Encryption Methods
tags:
  - wireless
  - encryption
  - security
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wireless Encryption on Linux

> [!info]+ Key idea
>
> Wireless encryption protects the radio link between a client and an access point. The generations moved from broken WEP through TKIP to AES-based CCMP and GCMP, and the strength of the result still depends on key management.

## 1. Fundamentals: what wireless encryption protects

Wireless encryption protects data as it travels over the air between a client and an access point. It is applied at the data link layer, below IP, which means it covers the entire higher-layer packet while it is on the radio link. Once a frame reaches the access point, the encryption is removed and the packet continues onto the wired network, where a different set of protections applies. This is why wireless encryption does not replace HTTPS: it protects only one hop, and it does not protect data after it leaves the wireless segment or after it passes through the access point onto the wired network. See [[Data-Frames]].

An encryption protocol must provide two properties. Confidentiality means an observer cannot read the data. Integrity means a receiver can detect modification. Early WEP tried to provide both but failed at each, as described in [[WEP-Linux]], which is why it is studied as an example of design failure rather than used as a control. Modern protocols use authenticated encryption, which combines the two in a single construction. The protocols are WPA with TKIP, WPA2 with CCMP, and WPA3 with CCMP or GCMP, covered in [[WPA-Linux]], [[WPA2-Linux]], and [[WPA3-Linux]]. Each generation was created because the previous one had demonstrated weaknesses, so the history is a practical guide to what current configuration should avoid.

Encryption is only as strong as the key and the way that key is managed, including how often it changes and how it is derived from a user's password or an authentication exchange. In Personal mode the key comes from a password, and a weak password can be recovered from a captured handshake as described in [[Wordlist-Based-Auditing]]. In Enterprise mode the key comes from 802.1X authentication, described in [[802.1X-Linux]]. Key management and encryption are therefore inseparable in practice.

> [!warning]+ Authorized lab only
>
> Configure and analyse encryption only on an access point you own or a prepared capture with dummy credentials. Never read traffic from networks you do not own.

## 2. History of wireless ciphers

The first 802.11 security protocol, WEP, used the RC4 stream cipher with a short initialization vector and CRC-32 for integrity. It was broken shortly after publication. WPA introduced TKIP, which kept RC4 but added per-frame key mixing and a cryptographic integrity check called Michael. TKIP was a compatibility bridge and is now deprecated. WPA2 introduced CCMP, based on AES, which provided authenticated encryption with a strong integrity tag. WPA3 retains CCMP in its baseline and adds GCMP in the strongest enterprise mode.

The pattern is clear: each generation replaced a mechanism whose weaknesses had been demonstrated. RC4 with short initialization vectors failed because key streams repeated. CRC failed because it was linear and could be recomputed by an attacker. TKIP's Michael check failed because it was designed for old hardware with severe constraints. AES-based modes avoided these problems by using modern authenticated encryption with per-frame keys derived from a counter and packet number. Understanding the failures explains why the current design looks the way it does.

### 2.1 Cipher comparison

| Protocol | Cipher | Integrity | Status |
|---|---|---|---|
| WEP | RC4 with 24-bit IV | CRC-32 | Broken and deprecated |
| WPA | TKIP with RC4 | Michael | Deprecated |
| WPA2 | CCMP with AES | CBC-MAC | Current baseline |
| WPA3 | CCMP or GCMP | CBC-MAC or GCM | Current recommended |

The table summarises the landscape. A modern network should use CCMP or GCMP only. A network advertising TKIP is a finding that warrants remediation, as described in [[Wireless-Defense-Linux]].

## 3. Technical internals: CCMP and GCMP

CCMP uses AES in Counter mode for encryption and Cipher Block Chaining Message Authentication Code for integrity. Each frame carries a packet number, which is combined with the transmitter address and a priority value to form a nonce for the counter. A per-frame key is derived from the temporal key and the packet number. The counter mode encrypts the payload, and the CBC-MAC computes an integrity tag over the header and payload. The receiver recomputes the tag and discards frames that fail.

This construction provides several properties that earlier protocols lacked. Confidentiality comes from counter mode. Integrity comes from the tag. Replay protection comes from the packet number, because a receiver discards frames with an older number. Freshness per frame comes from deriving a different key for each packet number. Together these address every failure of WEP. The components are described in [[PTK]] and [[GTK]].

GCMP uses Galois Counter Mode instead. It provides authenticated encryption with a single pass and supports a larger integrity tag. In the strongest WPA3-Enterprise certification mode, GCMP with a 256-bit key is used. GCMP is more efficient in hardware, which is why it is attractive for high-throughput equipment that supports the strengthened WPA3-Enterprise mode. Both CCMP and GCMP are considered secure when implemented correctly and configured with strong keys. Both modes are considered secure when implemented correctly, with current firmware and sound key management.

### 3.1 The packet number

The packet number is a 48-bit counter carried in the CCMP or GCMP header. It serves three roles: it prevents replay, it contributes to the nonce for encryption, and it helps derive the per-frame key. Because it increases for every frame, the same key stream is never reused with the same nonce. This directly fixes the IV reuse problem of WEP. If a receiver sees a frame with a packet number lower than the highest it has accepted, it drops the frame.

### 3.2 Protected management frames

Original WPA2 protected data frames but not management frames, which left deauthentication attacks possible as described in [[Deauthentication-Linux]]. The 802.11w amendment added integrity protection for a subset of management frames using the same cryptographic machinery. WPA3 makes this a standard requirement. When reading a beacon, the RSN capabilities field tells you whether management frame protection is capable or required. See [[Management-Frames]].

## 4. Practical: identifying encryption on Linux

The following commands identify the cipher suite in use on your own lab network.

```bash
# Show the security suite of an association
iw dev wlan0 link

# Extract cipher and key management from beacons
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid -e wlan.rsn.pairwise -e wlan.rsn.akms.type -e wlan.rsn.capabilities
```

The pairwise cipher field identifies CCMP or GCMP. The key management field identifies PSK, 802.1X, or SAE. The capabilities field shows management frame protection settings. Together these describe the network's security configuration more accurately than any single field.

```bash
# Check that data frames are protected
tshark -r lab_capture-01.cap -Y 'wlan.fc.type == 2' \
  -T fields -e wlan.fc.protected | sort | uniq -c
```

In a properly secured network, every data frame for that BSSID should have the protected bit set without exception. A zero value indicates an unprotected data frame, which deserves investigation. It may be from a different network in range, or it may indicate a configuration problem on your own access point. Confirm the BSSID before drawing conclusions, as described in [[BSSID]].

> [!tip]+ Read the beacon, not the name
>
> The RSN element is the authoritative description of the encryption suite. The network name and the product generation do not tell you which cipher is active.

## 5. Security analysis: encryption is not enough

Strong encryption does not compensate for weak authentication. A WPA2 network using CCMP with a short password is still vulnerable to offline password recovery, as described in [[Wordlist-Based-Auditing]]. The attacker does not break AES; they bypass it by learning the key. This is why key management is part of encryption security. WPA3's SAE addresses the password problem, described in [[SAE]].

Encryption also does not provide anonymity. The MAC addresses and frame patterns remain visible, so an observer can see which devices are active and how much traffic they generate. Application-layer encryption such as HTTPS still matters end to end. On an open network with a captive portal, the portal does not encrypt the radio link at all. These distinctions are summarised in [[Wireless-Authentication-Linux]].

Implementation quality matters. A correct protocol can be implemented badly, for example with predictable nonces or poor random number generation. Such bugs can undermine the design completely. Keeping firmware and drivers updated is therefore a security control, not merely maintenance. Driver and hardware issues are discussed in [[Driver-Compatibility]].

## 6. Advanced: traffic analysis despite encryption

Even with strong encryption, an observer can perform traffic analysis. Frame sizes, timing, and direction reveal patterns. A video call produces a distinctive stream of large frames, while a voice call produces small regular frames. The QoS field in data frames, described in [[Data-Frames]], classifies traffic and further reveals its type. These observations do not require the key and are difficult to prevent at the link layer.

Padding all frames to a constant size and adding cover traffic can reduce leakage, but these techniques are rarely used in WiFi because of cost and complexity. The practical defense is application-layer encryption and, where appropriate, a VPN, which hides endpoints and content from observers on the local segment. In a lab you can demonstrate the difference by capturing the same application with and without a VPN and comparing what is visible. Keep all traffic inside your own lab.

For analysis, a script can compute frame size distributions by BSSID and time window. This is a simple form of traffic profiling and can be useful for baseline building. Treat all parsed values as untrusted and validate frame lengths before use. The results should be reported as observations, not as proof of a specific application, because many applications share similar patterns. See [[Capture-Analysis]] for the analysis workflow.

## 7. Worked lab scenario

Configure your lab access point with WPA2 and CCMP, associate one client, and capture the exchange. Read the RSN element to confirm the pairwise cipher, and verify that all data frames have the protected bit set. Then change the access point to WPA3 with GCMP if the hardware supports it and repeat, comparing the advertised cipher. Next, enable a mode that permits TKIP if available and observe how the RSN element changes, then restore the secure configuration. Record commands and observed values without inventing output. All activity must remain in your own isolated lab with dummy credentials.

## 8. Why per-frame keys matter

A principle that runs through modern wireless encryption is that one key should never be used too many times with the same nonce. WEP failed largely because the initialization vector was short and repeated. CCMP and GCMP avoid this by deriving a distinct key for each frame from the temporal key and the packet number. Even though the long-term temporal key is reused across the session, the effective key stream for each frame is unique. This is a general cryptographic lesson: the way a key is used matters as much as its length.

The packet number is 48 bits, which is large enough that reuse is not practical within a session. When it approaches its limit, the session must be rekeyed through a new handshake. This is rarely reached in normal use, but it shows that the designers considered key lifetime explicitly. A receiver checks the counter and rejects old frames, which also blocks replay. The combination of uniqueness and replay protection is why recorded frames cannot be retransmitted to inject traffic, a property WEP lacked entirely. See [[WEP-Linux]].

For an analyst, the packet number is visible in the CCMP header, so it can be used to spot anomalies. A gap in packet numbers may mean lost frames or interference. A repeated number may mean a retransmission or a crafted frame. Correlating packet numbers with the Retry bit in Frame Control helps distinguish the two, as described in [[Wireless-Frames]]. This is a concrete example of how understanding encryption internals improves capture analysis even without knowing the key.

## 9. Securing an owned access point

Applying the encryption lessons to an owned access point is straightforward. Choose WPA2 with CCMP or WPA3 with GCMP where supported, and disable WPA, TKIP, and WEP entirely. Enable management frame protection so deauthentication frames are authenticated, as described in [[Wireless-Defense-Linux]]. Disable WPS because it can expose the network key regardless of the cipher. Use a long random dummy key in the lab or enterprise authentication with certificates where possible. Keep firmware current so implementation bugs are fixed.

Verify each setting from the beacon and from an association rather than trusting the configuration page. The RSN element shows the pairwise cipher, the key management suite, and the management frame protection flags. A data frame capture should show the protected bit set on every frame for that BSSID. A beacon advertising TKIP alongside CCMP means mixed mode, which permits a weaker suite and should be corrected. These checks turn a configuration claim into evidence.

In an enterprise, encryption settings should be consistent across all bands and access points. A dual-band device often runs several radios, and it is easy to secure one while leaving another weak, as discussed in [[6-GHz-Linux]]. A client that roams to the weaker radio loses the benefit. Inventory each radio and verify each separately. This habit of verifying every radio and every band is part of a reliable defense programme.

## 10. Common mistakes

A common mistake is assuming encryption proves network identity. It does not; authentication is a separate control.

Another mistake is calling a network secure because it uses AES. The key management may still be weak.

A third mistake is forgetting that management frames are not encrypted by WPA2 without 802.11w, which leaves deauthentication possible. Even with 802.11w, management frames are authenticated but still readable, so network names and addresses remain visible.

A fourth mistake is assuming that a protected bit on a data frame identifies the cipher. The bit only means encryption is applied; the RSN element in the beacon identifies the actual suite. Read both before reporting a finding.

## References

- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi CERTIFIED WPA3" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa3. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
