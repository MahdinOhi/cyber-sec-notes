---
title: PTK
aliases:
  - Pairwise Transient Key
  - WPA Session Keys
tags:
  - wireless
  - security
  - keys
  - wpa
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# PTK

> [!info]+ Key idea
>
> The Pairwise Transient Key is the set of operational keys derived by the four-way handshake from the PMK, the nonces, and the MAC addresses. It is unique to one client and one session, and it actually protects unicast traffic.

## 1. Fundamentals: what the PTK is

The Pairwise Transient Key, shortened to PTK, is the key material used to protect unicast traffic between one client and one access point during a session. It is derived in the four-way handshake from the Pairwise Master Key plus the two random nonces and the two MAC addresses, as described in [[Four-Way-Handshake]] and [[PMK]]. Because the nonces are random, the PTK is different on every association even when the password is unchanged.

The PTK is not a single key but a structured block of key material, and the exact structure depends on the negotiated cipher suite. Treating it as one undifferentiated secret hides the reason the handshake is designed the way it is.

The derivation also binds the keys to the physical parties through their MAC addresses. This is why the addresses appear as explicit inputs rather than being inferred from the frame headers. A derived key for one client cannot be used by another client, even on the same network, because the addresses differ. This binding is a deliberate defense against key reuse across devices and is one of the reasons the handshake is more robust than the mechanisms used by WEP. Different parts serve different purposes. One part computes integrity checks during the handshake, one encrypts the group key when it is delivered, and the rest protect data frames. This separation follows the principle that a key should be used for one purpose. Reusing one key for encryption and integrity checks is a common design mistake, and the PTK structure avoids it.

Understanding the PTK matters for two reasons. First, it explains why a captured handshake lets an attacker test passwords offline: the integrity check in the handshake is computed with a part of the PTK derived from the password. Second, it explains why capturing data frames does not reveal the key: the PTK is never transmitted, only derived independently by both parties. See [[Handshake-Concepts]].

> [!warning]+ Authorized lab only
>
> Derive PTKs only from dummy credentials in an isolated lab or a prepared capture. Never attempt to recover real keys or read traffic from networks you do not own.

## 2. History and design

The PTK concept comes from IEEE 802.11i and its RSN framework. The designers wanted session keys that were fresh, unique per client, and separated by purpose. Earlier WEP used one key more or less directly for encryption and integrity, which contributed to its failure. Deriving a structured PTK through a pseudorandom function solved several problems at once: it avoided long-term key reuse, it bound the keys to the specific parties and session, and it produced the different key types needed by the protocol.

The design has survived essentially unchanged from WPA through WPA2 and into WPA3. In WPA3 the master key comes from SAE rather than from a pre-shared key, but the four-way handshake still derives the PTK from it. This continuity is useful for students: once you understand the PTK derivation, you understand a core part of all modern WiFi security. The protocol generations are covered in [[WPA-Linux]], [[WPA2-Linux]], and [[WPA3-Linux]].

## 3. Technical internals: PTK components and derivation

The PTK is produced by a pseudorandom function whose inputs are the PMK and a concatenation of fixed labels, the AP nonce, the client nonce, the access point MAC address, and the client MAC address. The output length depends on the cipher suite, so the RSN element in the beacon tells you which PTK layout to expect in a given network. For CCMP with AES the PTK is 48 bytes, while for TKIP it is 64 bytes. The exact construction is specified in IEEE 802.11i.

The PTK is split into the following components.

| Component | Purpose |
|---|---|
| Key Confirmation Key (KCK) | Computes integrity checks in the handshake |
| Key Encryption Key (KEK) | Encrypts the group key in handshake message 3 |
| Temporal Key (TK) | Encrypts and decrypts unicast data frames |
| Rx MIC Key | Verifies integrity of received data frames |
| Tx MIC Key | Computes integrity of transmitted data frames |

The KCK and KEK are used only during the handshake and are never used to protect ordinary user traffic. The temporal key and the MIC keys protect data frames. The receive and transmit integrity keys are separate because the two directions of traffic are independent. This structure means that a compromise of one component does not automatically expose the others, and it prevents an attacker from reflecting a frame back to its sender with a valid integrity check.

### 3.1 Why the nonces and addresses matter

Including the nonces makes the PTK unique to a session. Including the MAC addresses binds the keys to the specific client and access point, so the same keys cannot be reused elsewhere. An attacker who records a handshake and later tries to join the network cannot reuse the PTK because the new session has new nonces. This is why replay of a recorded handshake does not grant access, and why each capture must be analysed independently.

For the offline password test, the attacker knows the nonces and addresses because they are sent in the clear, and the SSID because it is in beacons. The only unknown is the PMK, which comes from the password. Deriving a candidate PTK from a guessed password and checking the recorded integrity check is therefore possible, which is exactly how offline auditing works. See [[PMK]] and [[Wordlist-Based-Auditing]].

### 3.2 PTK lifetime and renewal

The PTK is valid for the association and is discarded when the session ends, so a later session derives entirely new keys even between the same two devices. When a client disassociates and reconnects, a new four-way handshake produces a new PTK. Rekeying can also happen during a long session. In a capture, several handshakes for the same client may appear over time. This is normal, and it is why a single long capture can contain multiple sets of nonces. Analysts should group handshake frames by association before interpreting them, as described in [[Capture-Analysis]].

## 4. Practical: observing PTK-dependent values on Linux

The PTK itself is secret and cannot be read from a capture. What you can observe are the handshake fields that depend on it. The following commands extract those fields from a lab capture.

```bash
# Show EAPOL key frames with nonces and integrity data
tshark -r hs_lab-01.cap -Y 'eapol' \
  -T fields -e frame.number -e wlan.eapol.key.nonce -e wlan.eapol.key.key_info -e wlan.eapol.key.mic
```

The field `wlan.eapol.key.mic` is the integrity value computed with the KCK, which is part of the PTK. The nonce and key information flags let you identify each message of the handshake. In a lab where you know the password, you can reproduce the derivation and verify that the computed KCK reproduces the recorded integrity value. This is an excellent exercise for understanding the relationship between password, PMK, and PTK.

```bash
# Show the MAC addresses used in the derivation
tshark -r hs_lab-01.cap -Y 'eapol' \
  -T fields -e frame.number -e wlan.sa -e wlan.da
```

These addresses are the client and access point MAC addresses used in the PTK derivation. Confirming them avoids a common error in an educational derivation: using the wrong address order. The specification defines the order precisely, and a reversal produces a wrong PTK.

> [!tip]+ Verify with a known dummy key
>
> In a teaching lab, derive the PTK from a known dummy password and verify it against the recorded integrity check. A match confirms that you understood the derivation; a mismatch usually means a wrong SSID, address order, or nonce.

## 5. Security analysis: what the PTK means for attacks

A PTK that is derived from a strong PMK is effectively unguessable. An attacker cannot derive it from observed traffic because the nonces are public but the PMK is not. This is why attacking the cipher directly is not practical against WPA2 with CCMP. The attack surface is the password, which determines the PMK and therefore the PTK. This is the central lesson of the WPA2 workflow and the reason WPA3 introduced SAE, described in [[SAE]].

If an attacker obtains the PTK by any means, they can decrypt that session's unicast traffic and inject valid frames. Protecting the PTK depends on protecting the PMK and on the handshake being implemented correctly. Implementation bugs in nonce generation would be serious, because predictable nonces could make keys reproducible. This is why serious implementations use a cryptographically secure random source. Students should never implement their own nonce generator in a real system.

Detection of PTK compromise is difficult from the radio side, because an attacker with the key looks like a legitimate client. The best defense is prevention: strong keys, enterprise authentication, and updated firmware. Monitoring focuses on behaviours that indicate a rogue device, described in [[Wireless-Monitoring]] and [[Rogue-Access-Points-Linux]].

## 6. Advanced: purpose separation and reflection attacks

Using separate transmit and receive integrity keys prevents a simple reflection attack. If the same key were used in both directions, an attacker could capture a frame from one party and send it back, and the integrity check would still be valid. With separate keys, a frame sent in the wrong direction fails verification. This is a good example of how small design choices in a protocol prevent entire classes of attack.

The distinction between the KCK and the data integrity keys also matters. The KCK is used only during the handshake and is not used to protect data, so an attacker cannot use a captured handshake integrity value to forge a data frame. In TKIP, the integrity check was weaker, which contributed to its deprecation. In CCMP, the CBC-MAC construction is an authenticated encryption mode with a strong tag. These differences are compared in [[Wireless-Encryption-Linux]].

For automation, a lab script can parse the four EAPOL frames, extract the nonces and addresses, derive a candidate PTK from a known password, and verify the integrity values. This is essentially a teaching reimplementation of the first stage of an offline auditor. Label it as educational, use a maintained cryptographic library, and never run it against real networks. A small self-check that compares the derived KCK with the recorded integrity value confirms correctness without any external dependency.

## 7. The PTK across protocol generations

The PTK derivation is remarkably stable across WPA, WPA2, and WPA3. In WPA the resulting structure is 64 bytes to accommodate TKIP, with different key components. In WPA2 with CCMP it is 48 bytes. In WPA3 the master key arrives from SAE rather than from a pre-shared key, but the four-way handshake still derives a PTK from it and distributes the group key. This stability is useful for learning: once you understand how the nonces, addresses, and PMK feed the derivation, you understand a core mechanism used for more than twenty years.

The differences that matter are in the cipher suite and the integrity construction. TKIP's Michael check was designed for old hardware and has known limitations. CCMP uses CBC-MAC with AES, and GCMP used in the strongest enterprise mode uses Galois Counter Mode. The PTK components are mapped differently for each suite, which is why the output length changes. When reading a capture, identify the pairwise cipher from the RSN element before reasoning about the PTK structure, because the field layout depends on it. See [[Wireless-Encryption-Linux]].

A practical consequence is that a tool written for WPA2 PTK derivation may need adjustment for WPA3 or TKIP. The inputs are similar but the output length and component layout differ. Always check the tool documentation and the assumed version before trusting a result. This is a common source of confusion in labs that mix protocol generations, and it is a reason to record the exact configuration of the lab access point.

## 8. Worked verification scenario

In a lab where you know the dummy password, derive the PMK from the password and SSID, then derive the PTK from the captured nonces and addresses. Compare the derived KCK against the integrity value in handshake message 2. A match proves that you reproduced the derivation correctly. Then repeat with a deliberately wrong password and observe that the integrity check fails. This pair of results demonstrates exactly what an offline auditing tool does at scale: it repeats the derivation for many candidates and reports the one that matches.

Next, examine the group key in message 3. It is encrypted with the KEK, which is derived from the PMK, so it is not directly readable without the correct key. Confirm that the KEK is distinct from the KCK by noting that one is used for integrity checks and the other for encryption. Finally, look at data frames after the handshake and confirm that the Protected Frame bit is set, showing that the temporal key is now in use. Record the commands and observed values without inventing output, and keep every credential as a dummy value. All work must stay inside your own isolated lab.

## 9. Common mistakes

A common mistake is saying the PTK is transmitted in the handshake. It is not; only values derived from it are transmitted, and the PTK itself is computed independently by both parties.

Another mistake is confusing the PTK with the group key. The PTK protects unicast traffic for one client, while the GTK protects multicast and broadcast for the whole network.

A third mistake is reusing a PTK across sessions. Fresh nonces make every session key unique, which is a core security property. That is why the same password cannot produce the same traffic key twice, and why rekeying during a long session does not weaken it.

A fourth mistake is assuming the PTK protects broadcast traffic. It protects unicast traffic between one client and the access point. Broadcast and multicast frames use the group key, which is distributed during the handshake and described in [[GTK]]. Mixing the two up leads to incorrect conclusions when analysing captures from networks with several active clients.

## References

- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Wireshark Documentation, "EAPOL" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/e/eapol.html. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Aircrack-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=aircrack-ng. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi Protected Access 2" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa2. Accessed 2026-11-25.
