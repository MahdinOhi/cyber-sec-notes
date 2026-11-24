---
title: WPA3 on Linux
aliases:
  - WPA3 Security
  - WiFi Protected Access 3
tags:
  - wireless
  - security
  - wpa3
  - sae
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# WPA3 on Linux

> [!info]+ Key idea
>
> WPA3 replaces the pre-shared key exchange with SAE, which resists the offline dictionary attack that works against WPA2. It also strengthens encryption and makes management frame protection standard, but legacy support and transition modes limit its benefits.

## 1. Fundamentals: what WPA3 changes

WiFi Protected Access 3, shortened to WPA3, was announced by the WiFi Alliance in 2018 as the successor to WPA2. Its most important change is the replacement of the pre-shared key exchange with the Simultaneous Authentication of Equals protocol, abbreviated SAE. SAE is a password-authenticated key exchange that resists the offline dictionary attack: an attacker who records an exchange cannot test password guesses against it without interacting with the network for each guess. This directly addresses the main weakness of WPA2-Personal, described in [[WPA2-Linux]].

WPA3 also introduces stronger encryption. WPA3-Personal uses CCMP in its baseline certification, while WPA3-Enterprise can require GCMP, which uses the Galois Counter Mode with a larger integrity tag. Management frame protection becomes standard rather than optional, which reduces deauthentication attacks as described in [[Deauthentication-Linux]]. These improvements are meaningful, but they depend on both the access point and the client supporting the features and on the network being configured in a pure WPA3 mode.

WPA3 exists in Personal and Enterprise forms. Personal, also called WPA3-SAE, uses a password but with a safer exchange. Enterprise uses 802.1X with a RADIUS server and stronger cryptographic requirements, described in [[802.1X-Linux]]. The Personal form is the one most relevant to a lab comparison with WPA2, because it changes what a captured handshake reveals. See [[SAE]] and [[WPA3-Limitations]].

> [!warning]+ Authorized lab only
>
> Configure and analyse WPA3 only on an access point you own, using dummy passwords. Never target a third-party network, and never use real credentials or leaked password lists.

## 2. History and adoption

The WiFi Alliance introduced WPA3 in 2018, several years after WPA2 became universal. The delay reflected both the need for a better password protocol and the challenge of upgrading a very large installed base. SAE had been studied for years, including a formal analysis that showed why it resists offline guessing when implemented correctly. The protocol was adapted for WiFi and became the basis of WPA3-Personal.

Adoption has been gradual. New devices from roughly 2019 onward often support WPA3, but older devices do not, and many networks run in a transition mode that supports both WPA2 and WPA3. The transition mode is a practical compromise that preserves compatibility but reintroduces some of the weaknesses WPA3 was designed to remove. In particular, a client using WPA2 in a mixed network is still vulnerable to offline guessing, and a downgrade attack can sometimes steer a WPA3-capable client to WPA2. This is discussed in [[WPA3-Limitations]].

The 6 GHz band is significant for WPA3 because certification in that band requires modern security, as described in [[6-GHz-Linux]]. A network operating only in 6 GHz is therefore likely to use WPA3 with SAE and protected management frames, giving it a stronger baseline than an old 2.4 GHz network. This is a property of certification and deployment, not of the frequency itself.

## 3. Technical internals: SAE and the key hierarchy

SAE is a simultaneous exchange in which both sides contribute to the key derivation. Unlike WPA2, where the client sends data that lets an observer verify a password guess, SAE uses a commitment and confirmation exchange that does not reveal information usable for offline guessing. Each attempt requires a fresh interaction with the network, so an attacker cannot test millions of guesses from a single recording. This is the central security improvement.

The details of SAE are covered in [[SAE]]. In outline, both sides derive a shared secret from the password using a method based on a finite field or an elliptic curve, exchange commitments, and then confirm that the same value was derived. A successful exchange produces the Pairwise Master Key, described in [[PMK]]. From that key, the familiar four-way handshake derives the operational keys, including the Pairwise Transient Key and group keys, described in [[PTK]] and [[GTK]]. The four-way handshake still exists in WPA3; what changed is how the master key is established.

WPA3-Enterprise adds requirements for authenticated encryption with GCMP and a 256-bit key in the strongest certification mode. It also requires certificate-based server authentication, which lets a client verify that it is talking to the legitimate network. This addresses evil twin attacks, described in [[Evil-Twin-Linux]], because a fake access point without the correct certificate is rejected by the client. The 802.1X architecture is described in [[802.1X-Linux]].

### 3.1 SAE and capsule concepts

In WPA3 the exchange is sometimes described as a dragonfly handshake, which is the informal name of SAE. A later amendment introduced SAE with hash-to-element and additional robustness, and management frame protection using the Protected Management Frames mechanisms is integral. The exact terms vary across documents, so focus on the properties: password-authenticated key exchange, resistance to offline dictionary attack, and authenticated management frames. Avoid relying on informal names when writing a report.

### 3.2 Transition mode and downgrade

WPA3 transition mode allows WPA2 and WPA3 clients on the same network. The access point advertises both suites. A vulnerability was identified in early implementations where an attacker could force a WPA3 client to use WPA2 by forging beacon and probe frames, because management frame protection was not yet mandatory during the transition. This is a real limitation that must be stated accurately: WPA3 in transition mode is not equivalent to WPA3 in a pure mode. The defense is to move to WPA3-only once client inventory permits. See [[WPA3-Limitations]].

## 4. Practical: identifying WPA3 on Linux

The following commands identify WPA3 in a lab. They are for assessment and comparison, not for attacking any network.

```bash
# Show the security suite of an association
iw dev wlan0 link

# Extract RSN authentication and cipher fields from beacons
tshark -r wpa3_lab.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid -e wlan.rsn.akms.type -e wlan.rsn.pairwise -e wlan.rsn.capabilities
```

WPA3-SAE is advertised in the RSN element with an authentication and key management suite that identifies SAE. A network advertising SAE and CCMP, with management frame protection required, is a modern WPA3-Personal configuration. A network advertising both PSK and SAE is in transition mode. The `wlan.rsn.capabilities` field reveals the management frame protection settings.

```bash
# Count EAPOL frames to observe the exchange
tshark -r wpa3_lab.cap -Y 'eapol' -T fields -e frame.number -e eapol.type | sort -k 2
```

A WPA3 association still produces EAPOL frames, but the exchange differs from WPA2 because the SAE authentication happens first. Do not apply the WPA2 wordlist workflow to a WPA3 capture; it will not work as expected. The reason is explained in [[Handshake-Concepts]] and [[WPA3-Limitations]].

> [!tip]+ Verify the suite
>
> Confirm the authentication suite from the RSN element before deciding which analysis workflow applies. Applying a WPA2 tool to a WPA3 network produces misleading results and wastes time.

## 5. Security analysis: what WPA3 solves and what it does not

WPA3 solves the offline dictionary attack against a captured handshake. This is a substantial and real improvement for Personal networks, where weak passwords are common. It also makes management frame protection standard, which reduces deauthentication attacks. In Enterprise mode, stronger encryption and certificate validation improve both confidentiality and network identity.

WPA3 does not make a password irrelevant. A very weak password can still be guessed by an attacker who interacts with the network repeatedly, because online guessing remains possible, although rate limiting and the protocol design slow it down. WPA3 also does not protect against an evil twin that uses enterprise authentication with a certificate the client is misconfigured to trust. And it does not fix implementation bugs, which is why firmware updates remain important. These limits are documented in [[WPA3-Limitations]].

A mixed WPA2 and WPA3 network is weaker than a pure WPA3 network. An attacker can target a WPA2 client or attempt a downgrade. Therefore the security benefit of WPA3 depends on retiring legacy clients. Network administrators should inventory devices, enable WPA3-only mode where possible, and document any legacy exceptions. This is part of [[Wireless-Defense-Linux]].

Detection of downgrade attempts involves monitoring beacons for unexpected suite advertisements and management frame protection settings, as described in [[Wireless-Monitoring]]. Because the attack involves crafted frames, it can be detected by comparing observed information elements with the expected configuration for your own access point.

## 6. Advanced: enterprise requirements and forward secrecy

WPA3-Enterprise in its strongest certification mode requires a 256-bit key and GCMP with authenticated encryption, and it requires server certificate validation. This gives clients a cryptographic way to verify the network, which is exactly what is missing from a network identified only by its name. It also gives enterprises stronger protection against an attacker who records traffic and later obtains a key, because the key exchange is designed so that session keys are not simply derived from a long-lived password. This property is related to forward secrecy, meaning that compromise of a long-term key does not reveal past sessions.

For an auditor, the practical difference is that the familiar offline password test is not applicable. Lab exercises should reflect this by demonstrating that a WPA3-SAE capture cannot be processed by the WPA2 workflow. That negative result is educational: it shows why the new protocol was designed. The lab should then demonstrate the remaining attacks that still apply, such as deauthentication against a transition-mode network or an evil twin with weak client settings, only within the owned lab.

Automation for WPA3 analysis is mostly about reading the RSN element and classifying the network as WPA3-only, transition, or WPA2-only. A script can parse the authentication suites from a capture and produce a report. Treat the parsed values as untrusted and validate them. When reporting, distinguish what the beacon advertises from what the access point actually enforces; they can differ if the device is misconfigured.

Key management in WPA3 still uses the four-way handshake to derive operational keys from the PMK, so the concepts in [[PMK]], [[PTK]], and [[GTK]] remain relevant. What changed is the path to the PMK. Keeping this separation clear prevents the common mistake of assuming WPA3 has no handshake at all.

## 7. Securing an owned access point with WPA3

To secure a lab access point with WPA3, set the security mode to WPA3-Personal with SAE, choose a long dummy password, enable management frame protection, and disable WPS. If the hardware supports a WPA3-only mode, prefer it over transition mode. Verify the configuration by reading the RSN element in beacons and by checking the association with `iw dev wlan0 link`. Confirm that no WPA2 pre-shared key suite is advertised unless you deliberately need legacy clients and have documented the exception.

If enterprise authentication is available, use 802.1X with a local RADIUS server configured with dummy identities and a test certificate. Ensure clients validate the server certificate so that they reject a fake access point. This demonstrates the strongest configuration and directly addresses the evil twin threat. Never connect a production identity provider or a real certificate authority to the practice lab.

After hardening, repeat the WPA2 capture workflow against the WPA3 network and record that it does not yield a testable handshake. Then, in transition mode, show that a WPA2 client can still be targeted and explain why a pure mode is preferable. This pair of experiments gives concrete evidence for the recommendation to migrate. All activity must remain on your own equipment with dummy credentials.

## 8. Why offline guessing worked in WPA2

To appreciate SAE, it helps to see exactly why the WPA2 workflow succeeds. In WPA2-Personal, the four-way handshake contains a message integrity check computed with keys derived from the pre-shared key. The password is never sent, but the integrity check acts as a verifier. An attacker who records the handshake can take a candidate password, derive the keys exactly as the client would, and recompute the integrity check. If it matches the recorded value, the candidate is correct. Because this computation happens entirely on the attacker's machine, the attacker can test millions of guesses without sending a single frame. This is described in [[Wordlist-Based-Auditing]] and [[PTK]].

SAE breaks this by using a key exchange in which the messages do not provide a verifier for a guessed password. Each guess requires a fresh exchange with the access point, because the attacker must solve a challenge that depends on the other side's random contribution. An attacker who only records a past exchange has nothing to test offline. This is not merely a longer key or a slower hash; it is a different protocol structure. The change is why the familiar capture-and-wordlist approach does not carry over to WPA3, as explained in [[Handshake-Concepts]].

The practical consequence for an auditor is that the workflow changes. For a WPA2-Personal network you capture a handshake and test a wordlist. For a WPA3-SAE network you instead assess configuration: is the network in pure mode, is management frame protection required, are passwords strong, and is enterprise authentication used where possible? The findings are different because the attack surface is different. Recording this distinction in a report demonstrates real understanding rather than tool familiarity.

## 9. Password quality still matters

SAE does not make a weak password strong. It prevents offline guessing from a passive capture, but an attacker who can interact with the network can still attempt guesses, albeit at a much slower rate and with detection opportunities. A short or common password therefore remains a bad choice. WPA3 implementations also include anti-clogging and rate-limiting mechanisms to make online guessing expensive, but these are implementation details that vary. Choose a long, random password regardless of the protocol.

In enterprise mode, the password concept is replaced by credentials or certificates handled through 802.1X. This is stronger because each user has a distinct identity and credentials can be revoked. It also removes the shared secret that every user would otherwise know. The trade-off is infrastructure complexity, which is why home networks still use Personal mode. A lab that demonstrates both modes gives a clear picture of the operational difference, described in [[802.1X-Linux]].

For an owned access point, the hardening checklist is short: WPA3-only mode if possible, a long dummy password, management frame protection enabled, WPS disabled, firmware updated, and low transmit power. Verify each setting from the beacon and the association rather than trusting the configuration page. This checklist is part of the broader defense program in [[Wireless-Defense-Linux]].

## 10. Common mistakes

A common mistake is calling WPA3 invulnerable. It fixes specific problems but has limits, especially in transition mode and with weak passwords.

Another mistake is applying the WPA2 wordlist workflow to a WPA3 capture. The exchange is different and the offline test does not apply.

A third mistake is enabling transition mode permanently for convenience. It preserves legacy compatibility at the cost of the main WPA3 benefit.

## References

- Wi-Fi Alliance, "Wi-Fi CERTIFIED WPA3" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa3. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- RFC 7664, "Dragonfly Key Exchange" — S. Housley, IETF, 2015. https://www.rfc-editor.org/rfc/rfc7664. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Aircrack-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=aircrack-ng. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
