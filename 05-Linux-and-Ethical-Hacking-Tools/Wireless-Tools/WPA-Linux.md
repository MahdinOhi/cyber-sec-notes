---
title: WPA on Linux
aliases:
  - WiFi Protected Access
  - WPA with TKIP
tags:
  - wireless
  - security
  - wpa
  - deprecated
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# WPA on Linux

> [!info]+ Key idea
>
> WPA was the interim replacement for WEP, adding a real integrity check and per-frame key mixing while keeping the RC4 cipher. It is now deprecated and should be replaced by WPA2 or WPA3.

## 1. Fundamentals: what WPA was

WiFi Protected Access, shortened to WPA, was introduced in 2003 as an interim security standard while the full IEEE 802.11i amendment was being completed. It addressed the urgent weaknesses of WEP without waiting for new hardware. WPA used the Temporal Key Integrity Protocol, shortened to TKIP, which kept the RC4 cipher used by WEP but added two crucial improvements: a longer initialization vector with per-frame key mixing, and a cryptographic message integrity check. It also introduced a proper four-way handshake to derive session keys from a master key. The four-way handshake is described in detail in [[Four-Way-Handshake]], and it is the focus of most capture exercises.

The key idea is that WPA made WEP-style hardware usable for a few more years. Manufacturers could often support WPA with a firmware or driver update because the underlying cipher was unchanged. This was a pragmatic decision during a transition, not a long-term design. The permanent replacement, WPA2, used AES-based CCMP and is described in [[WPA2-Linux]]. WPA is now deprecated and should not be used on any network, including a lab that is connected to anything of value.

WPA existed in two forms. WPA-Personal, also called WPA-PSK, used a pre-shared key, similar to a password entered on both the access point and clients. WPA-Enterprise used 802.1X with a RADIUS server for per-user authentication, described in [[802.1X-Linux]] and [[RADIUS-Linux]], rather than relying on one key shared by every user. The Personal form is the one relevant to the Aircrack-ng workflow because a captured handshake can be tested against a wordlist offline. That workflow is explained in [[Handshake-Concepts]].

> [!warning]+ Authorized lab only
>
> Configure WPA only in an isolated lab for historical comparison. Never use it on a network you operate for real purposes, and never test it against a third-party network. Use dummy credentials only.

## 2. History and transition

WPA was announced by the WiFi Alliance in 2003, based on a draft of IEEE 802.11i. The final 802.11i amendment was ratified in 2004 and defined the Robust Security Network framework that became WPA2. WPA was therefore a bridge between the broken WEP era and the AES era. Its design was constrained by the need to run on old hardware, which is why it retained RC4. Understanding this constraint explains why WPA looks like a patch rather than a clean design.

The transition had practical consequences. Many devices from that period support WPA but not WPA2, and some networks were configured in mixed WPA and WPA2 mode to support both. A mixed mode forces the access point to accept the weaker protocol for at least some clients, which creates a downgrade path. Modern guidance is to disable WPA entirely and use WPA2 or WPA3 only. The defense implications are in [[Wireless-Defense-Linux]].

TKIP itself was later found to have weaknesses that allowed an attacker to decrypt short packets under certain conditions, and both WPA and TKIP were formally deprecated. The wifi alliance removed WPA from its current certification programmes. In a professional assessment, finding WPA is a significant issue that warrants replacement, even though it was a major improvement over WEP at the time.

## 3. Technical internals: TKIP and the handshake

TKIP improved on WEP in three ways. First, it used a forty-eight-bit initialization vector instead of twenty-four bits, greatly reducing the chance of reuse. Second, it mixed the key, the initialization vector, and the MAC address through a key mixing function to produce a per-frame key, so consecutive frames did not use the same RC4 key stream. Third, it added the Michael message integrity check, shortened to MIC, which is a cryptographic construction rather than a linear CRC. It also added a sequence number for replay protection.

These changes fixed the specific WEP failures described in [[WEP-Linux]], but RC4 remained a legacy cipher with known biases. TKIP also had a limit on the number of frames that could be sent before rekeying. When the limit was reached, the access point had to rekey the session, which added complexity. The four-way handshake was the mechanism that established fresh keys, and it became a permanent part of later protocols. See [[PMK]] and [[PTK]] for the key hierarchy.

### 3.1 Michael integrity check

The Michael MIC was designed to be implementable in hardware that could not handle AES. It is much stronger than CRC-32 but still not as strong as the cipher-based checks in CCMP. Michael had a limited number of uses before a rekey was required, and it was vulnerable to a crafted attack that could guess the MIC for a short packet. The response in later standards was countermeasures, such as pausing traffic after a MIC failure. This history shows why a clean design based on a modern authenticated cipher is preferable to patching an old one.

### 3.2 Pre-shared key weakness

In WPA-Personal, all clients share the same pre-shared key. The four-way handshake proves that a client knows the key without revealing it, but an attacker who records the handshake can test guesses offline. The quality of the key therefore determines the security. A short or common passphrase can be recovered with a wordlist, as described in [[Wordlist-Based-Auditing]]. This is true of WPA2-Personal as well, and it is the main reason WPA3 introduced SAE, described in [[SAE]].

## 4. Practical: identifying WPA on Linux

The following commands identify WPA in a lab capture or a configured access point. They are for assessment and reporting, not for using WPA operationally.

```bash
# Show the security suite of an association
iw dev wlan0 link

# Inspect beacon information elements for WPA and RSN
tshark -r legacy_capture.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid -e wlan.ssid -e wlan.tag.vendor.ssid -e wlan.rsn.version
```

WPA is advertised in a vendor-specific information element with ID 221, while WPA2 is advertised in the standard RSN element. A beacon with a WPA vendor element and no RSN element is a WPA-only network. A beacon with both may be in mixed mode. Confirm the interpretation with the access point configuration where possible, because vendor elements can carry other data too.

```bash
# Count EAPOL frames in a capture
tshark -r legacy_capture.cap -Y 'eapol' -T fields -e eapol.type | sort | uniq -c
```

EAPOL frames carry the four-way handshake. Seeing four key exchange frames is consistent with a WPA or WPA2 association. The distinction comes from the information elements and the cipher suite, not from the handshake alone. See [[Four-Way-Handshake]] and [[Handshake-Concepts]].

> [!tip]+ Report weak suites
>
> A network advertising WPA or TKIP should be reported for upgrade. Record the BSSID, the advertised suite, and the client impact before recommending a change. See [[Wireless-Defense-Linux]].

## 5. Security analysis: where WPA helps and where it falls short

WPA fixed the structural problems of WEP. Per-frame key mixing eliminated IV reuse in the WEP sense, and Michael provided a real integrity check. For its time it was a significant improvement. However, it kept an ageing cipher, and its integrity check was designed for hardware compatibility rather than long-term strength. These are design compromises that make WPA unsuitable today.

The practical attacks against WPA-Personal are the same class as against WPA2-Personal: capture the four-way handshake and test candidate passwords offline. The cipher difference does not help a weak password. The attack requires a monitor-mode adapter and a client association, both described in [[Packet-Capture-Wireless]] and [[Aireplay-ng]]. The impact is loss of confidentiality for the whole network because the key is shared. Detection of the offline attack is impossible from the victim side once the handshake is recorded; the only defense is a strong key or a protocol that resists offline guessing.

TKIP also has specific weaknesses that were demonstrated in research. These are mostly of historical interest because modern networks should not use TKIP at all. The correct mitigation for any WPA finding is migration, not tuning. For an owned lab, enable WPA2 or WPA3 and verify that TKIP is disabled in the configuration.

## 6. Advanced: why deprecated protocols persist

WPA persists because of long-lived embedded devices. Printers, cameras, industrial controllers, and medical equipment can remain in service for a decade or more, and some only support WPA. Replacing them can be expensive, which creates pressure to keep the old protocol. The professional response is a risk assessment: identify the devices, document what they access, isolate them on a separate network, and set a replacement date. This is a governance problem as much as a technical one.

Mixed-mode networks are the usual compromise. An access point set to WPA and WPA2 accepts both, which keeps old devices working but weakens the network for everyone. The reason is that an attacker can often force a client to negotiate the weaker suite by interfering with the stronger one. A network is only as secure as the weakest suite it accepts. The correct configuration is a single modern suite, with legacy devices moved elsewhere.

For analysis, a script can scan captures for beacons that advertise TKIP or WPA vendor elements and list the BSSIDs. This is a useful audit aid, but it must be paired with manual verification because vendor elements can be ambiguous. A report should distinguish confirmed findings from observations that need validation. Never mark an unverified observation as a confirmed vulnerability. This discipline is part of the reporting standards in the vault.

## 7. Worked lab scenario

If you have a legacy access point that supports WPA, configure it in an isolated lab with a dummy key and a single test client. Capture the beacons and confirm the WPA vendor element and the absence of an RSN element. Associate the client and capture the four EAPOL frames. Then reconfigure the same access point with WPA2 and a strong key, capture again, and compare the information elements and the cipher suite. Restore the secure configuration and retire the legacy mode. Record only what you observed, including the exact commands and the displayed values, without inventing output.

## 8. The 802.11i framework behind WPA

To understand WPA fully, it helps to see the framework it came from. The IEEE 802.11i amendment defined the Robust Security Network, usually shortened to RSN. RSN brought together several ideas that earlier security lacked. It defined an authentication and key management framework, a four-way handshake to derive fresh keys, a group key handshake to distribute keys for multicast traffic, and two confidentiality and integrity protocols: TKIP and CCMP. WPA implemented a subset of this framework with TKIP so that old hardware could be upgraded, while WPA2 implemented the full framework with CCMP.

The key hierarchy is central. A master key is established from either a pre-shared key or an 802.1X exchange. From that master key, the handshake derives a pairwise key hierarchy that is unique to a client and an access point, and a group key hierarchy shared among clients. The pairwise key protects unicast traffic between one client and the access point, while the group key protects broadcast and multicast traffic. This separation means that compromising a group key does not reveal every client's unicast traffic. The components are described in [[PMK]], [[PTK]], and [[GTK]].

The four-way handshake serves three purposes at once. It confirms that both sides know the master key, it derives the fresh session keys, and it exchanges the nonce values that make those keys unique to the session. Because the nonces are random, the same password produces different keys on every association. This is why a captured handshake cannot be replayed to impersonate a client and why each capture must be analysed on its own. The step-by-step exchange is described in [[Four-Way-Handshake]].

RSN also introduced the security suite negotiation seen in beacons. The RSN information element lists the authentication method, the pairwise cipher, and the group cipher that the network supports. A client and access point agree on a suite during association. A network that lists multiple suites allows a client to choose one, which is why a mixed configuration can lead to a weaker outcome. Reading this element in a capture tells you what the network permits, which is more informative than the network name or the marketing generation.

## 9. WPA in enterprise environments

Enterprise deployments of WPA used 802.1X rather than a shared pre-shared key. In that model, the client proves its identity to a RADIUS server using credentials or a certificate, and the server and client derive the master key without the access point ever seeing the credentials. This removes the shared password that makes Personal mode vulnerable to offline guessing. The access point acts as an authenticator, forwarding messages between the client and the server. The roles are described in [[802.1X-Linux]] and [[RADIUS-Linux]].

Because the master key is derived per user and per session, a compromised credential can be revoked without changing a network-wide password. This is a major operational advantage and a security improvement. However, it requires infrastructure: a RADIUS server, a certificate, and client configuration. A lab that wants to explore enterprise authentication needs those pieces and must use dummy identities only. An enterprise identity provider must never be connected to a practice lab.

The transition from WPA-Enterprise to WPA2-Enterprise was smoother than the Personal transition because the 802.1X part stayed the same. The main change was the cipher suite from TKIP to CCMP. This is a useful observation: much of the security architecture was right in WPA, and the problem was mainly the legacy cipher forced by hardware constraints. When studying modern networks, recognizing which parts are stable across generations and which changed helps you focus on what actually matters, which is the configuration of the suite and the strength of the credentials.

## 10. Common mistakes

A common mistake is treating WPA as equivalent to WPA2. They share the handshake concept but use different ciphers and integrity mechanisms, and WPA is deprecated.

Another mistake is assuming a complex passphrase makes WPA safe. It helps against offline guessing but does not fix the protocol's design compromises.

A third mistake is leaving mixed mode enabled for convenience. It allows a downgrade and undermines the stronger clients.

## References

- Wi-Fi Alliance, "Wi-Fi Protected Access" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-protected-access. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Aircrack-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=aircrack-ng. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
