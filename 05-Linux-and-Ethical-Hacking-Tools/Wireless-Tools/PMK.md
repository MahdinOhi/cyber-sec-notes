---
title: PMK
aliases:
  - Pairwise Master Key
  - WPA Master Key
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

# PMK

> [!info]+ Key idea
>
> The Pairwise Master Key is the top-level secret from which a session's operational keys are derived. In Personal mode it comes from the password and network name; in Enterprise mode it comes from 802.1X authentication.

## 1. Fundamentals: what the PMK is

The Pairwise Master Key, shortened to PMK, is the master secret shared between a client and an access point for a session. It is not used directly to encrypt traffic. Instead, the four-way handshake derives shorter-lived operational keys from it, as described in [[Four-Way-Handshake]]. The PMK is the root of the key hierarchy, and protecting it is essential: anyone who knows it can derive the keys for that session.

In WPA2-Personal, the PMK is derived from the pre-shared key and the network name through a password-based function. The network name matters because two networks with the same password but different names produce different keys. This is part of why changing the name changes the derived key. In WPA2-Enterprise, the PMK is produced by the 802.1X authentication exchange between the client and the RADIUS server, described in [[802.1X-Linux]] and [[RADIUS-Linux]]. The access point does not know the credentials and, in a well-designed setup, does not learn the master key from the authentication method directly.

The PMK is the value that offline password tools effectively recover, by deriving a candidate from each guessed password and testing it against the recorded handshake. It is worth remembering that the tool recovers the password, not the PMK directly, but the PMK is the intermediate value that makes the test possible. When an auditor tests a wordlist against a captured handshake, the tool derives a candidate PMK from each password guess and checks whether it produces the recorded integrity check. A successful match means the guessed password is correct. Thus the PMK is the bridge between a human-chosen password and the cryptographic keys, and it is why password strength dominates the security of Personal networks. See [[Wordlist-Based-Auditing]].

> [!warning]+ Authorized lab only
>
> Derive and test PMKs only with dummy passwords in an isolated lab or with a prepared capture. Never use real credentials or recovered passwords from third-party networks.

## 2. History and key hierarchy

The concept of a master key separated from operational keys comes from IEEE 802.11i. Earlier WEP used a single key more or less directly, which meant that key reuse and exposure were persistent problems. The RSN framework introduced a hierarchy: a master key is established once, and session keys are derived from it with fresh random values. This limits the amount of key material used with any one key and supports rekeying.

The hierarchy has two branches. The pairwise branch protects unicast traffic between one client and the access point, and the group branch protects multicast and broadcast traffic for all clients. The PMK is the root of both in a session. The pairwise branch yields the Pairwise Transient Key, described in [[PTK]], while the group branch yields the Group Temporal Key, described in [[GTK]]. The separation means that a group key update does not require re-establishing the pairwise relationship.

Understanding the hierarchy helps when reading a capture. The four-way handshake derives the pairwise keys, and the group key handshake distributes the group key. Both ultimately depend on the PMK, but they appear as distinct exchanges in the frame timeline. Misreading the group handshake as a new pairwise handshake is a common analysis error, discussed in [[Capture-Analysis]].

## 3. Technical internals: PMK derivation

In WPA2-Personal, the PMK is derived from the pre-shared key using a function based on PBKDF2, the Password-Based Key Derivation Function. The inputs are the password, the SSID as the salt, a fixed number of iterations, and a fixed output length. The SSID as salt means that the same password yields different PMKs on networks with different names. The iteration count makes each derivation deliberately slow, which raises the cost of guessing but does not prevent it.

```text
PMK = PBKDF2-HMAC-SHA1(password, SSID, 4096 iterations, 256-bit output)
```

This expression is a schematic description of the derivation used by WPA2-Personal; the exact specification is in IEEE 802.11i. It is not executable code. The important ideas are that the password is an input, the salt is the network name, and the derivation is intentionally expensive. An auditor who implements this once with a cryptographic library gains a much clearer understanding of why a wordlist attack is slow but still feasible for weak passwords.

In WPA2-Enterprise, the PMK is derived from the Extensible Authentication Protocol method used in 802.1X. Depending on the method, it may be derived from a password, a certificate exchange, or a tunneled authentication. The details vary, which is why enterprise networks are more complex and more secure. The access point typically receives the PMK from the authentication server and does not know the underlying credentials. This is why an offline wordlist attack against the handshake does not work when the PMK does not come from a shared password.

In WPA3-Personal, the PMK is the output of the SAE exchange rather than a direct function of the password, as described in [[SAE]]. This changes what an observer can derive from a captured exchange and is the main reason WPA3 resists offline guessing. The PMK still feeds the same four-way handshake, so the rest of the key hierarchy is familiar.

### 3.1 PMK identifier

The four-way handshake carries a PMK identifier that lets the access point and client refer to a cached PMK without repeating the full derivation, which is useful when a client moves between access points quickly. Caching is used to speed up roaming, where a client moves between access points and reuses a previously derived key. A PMK identifier that changes unexpectedly in a capture may indicate re-authentication or roaming. This is a useful clue when analysing client movement, described in [[BSSID-and-Client-Analysis]].

### 3.2 PMK lifetime

A PMK is valid for a limited time or a limited number of associations, after which authentication must run again to produce a fresh one. When it expires, a new authentication or SAE exchange produces a fresh PMK, followed by a new four-way handshake. In a long capture, several handshakes may appear for the same client. This is normal rekeying, not necessarily an attack. Correlate new handshakes with deauthentication and association frames before drawing conclusions, as explained in [[Capture-Analysis]].

## 4. Practical: observing PMK-related values on Linux

You cannot read the PMK directly from a capture; it is a secret. What you can observe are the handshake messages that depend on it and, in a lab, derive a candidate PMK from a known password. The following commands extract the relevant frames.

```bash
# Extract handshake frames with key information and nonces
tshark -r hs_lab-01.cap -Y 'eapol' \
  -T fields -e frame.number -e wlan.eapol.key.key_info -e wlan.eapol.key.nonce
```

The key information flags identify each message in the four-way handshake. The nonces are used with the addresses and the PMK to derive the PTK. In a lab where you know the password, you can reproduce the derivation with a maintained cryptographic library and check that the integrity value matches. This is an educational exercise and must use only dummy credentials.

```bash
# Show the SSID and BSSID of the captured network
tshark -r hs_lab-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.ssid -e wlan.bssid | sort -u
```

The SSID is required for the PMK derivation in Personal mode, and the BSSID is used in the PTK derivation. Confirming both before attempting an offline test avoids a common error: using the wrong network name produces a wrong PMK and a failed test even with the correct password.

> [!tip]+ Garbage in, wrong key out
>
> If an offline test with the known correct dummy password fails, check the SSID spelling, the capture completeness, and the tool version before suspecting the password. The SSID is a salt, so even a small difference changes the derived PMK.

## 5. Security analysis: why the PMK matters

The security of the PMK determines the security of the session. In Personal mode it inherits all the weaknesses of the password. A short password produces a PMK that can be recovered by testing guesses against a captured handshake. In Enterprise mode the PMK comes from a strong authentication exchange and cannot be guessed from handshake data. This is the fundamental security difference between the two modes and the reason enterprises use 802.1X.

The PMK is also a target in its own right. If an attacker obtains it by any means, they can derive the session keys and read traffic. In enterprise deployments, protecting the authentication server and the PMK delivery path is therefore important. The access point and server must be protected, and the authentication method must not allow the PMK to be extracted. This is an infrastructure security concern rather than a radio concern.

For an owned lab, the mitigation is to use a long random dummy key in Personal mode, or to use enterprise authentication with a local test server. Verify the security suite from the RSN element in beacons, and confirm that the network does not allow legacy protocols that would produce weaker keys. The hardening steps are collected in [[Wireless-Defense-Linux]].

## 6. Advanced: PMK caching and fast roaming

PMK caching lets a client and access point reuse a previously derived PMK for a short time. When the client reassociates, the handshake can skip the full authentication step because both sides still hold the cached key. This speeds up roaming, which matters for voice and real-time applications. In a capture you may see a shortened handshake for a reassociation, which is normal.

A related mechanism pre-authenticates with several access points before roaming, so that a PMK is ready when the client moves. In enterprise networks, fast roaming protocols reduce the delay further. These mechanisms are performance features, but they have security implications: a cached key remains valid for a period, and a device that leaves the network still holds the PMK until it expires. The group key is changed when membership changes to limit this exposure, as described in [[GTK]].

For analysis, a shortened handshake after a reassociation is not an error. Check the reassociation frames and the PMK identifier to understand what happened. Treating it as a failed handshake leads to incorrect conclusions about capture quality. This is a common issue in captures from enterprise networks with roaming enabled.

## 7. PMK in enterprise networks

In WPA2-Enterprise the PMK does not come from a shared password. Instead it is the result of an 802.1X authentication exchange between the client and a RADIUS server, using an Extensible Authentication Protocol method. The access point acts as an authenticator and forwards the exchange without knowing the client's credentials. Depending on the method, the PMK may be derived from a user password, a certificate, or a combination. The key point is that the access point does not hold a single secret shared by all users, and the client's credentials are not sent to the access point.

This architecture changes the attack surface completely. An attacker who captures the four-way handshake has material derived from the PMK, but there is no shared password to guess. Offline dictionary recovery against the handshake does not work in the way it does for Personal mode. An attacker would instead need to compromise user credentials, the authentication server, or the client. These are different security problems, usually harder and better monitored. The enterprise components are described in [[802.1X-Linux]] and [[RADIUS-Linux]].

For a lab that wants to demonstrate this, configure a local RADIUS server with dummy identities and a test certificate, and connect a client using 802.1X. Capture the exchange and observe that EAPOL identity frames appear before the four-way handshake. Compare this capture with a Personal-mode capture, where no identity exchange occurs. The difference in frame timeline makes the architectural distinction visible. Never connect a production identity provider to the practice lab.

## 8. Worked derivation scenario

A valuable lab exercise is to derive a PMK by hand, with help from a maintained library. Choose a dummy password and a lab SSID, then compute the PMK using the PBKDF2 construction with the SSID as salt and the parameters defined by the standard. Next, associate a client and capture the four-way handshake. From the captured nonces and addresses, derive the PTK from your computed PMK and verify that the recorded integrity check matches. This confirms the whole chain from password to session keys.

If the verification fails, work through the likely causes in order: the SSID may have a different spelling or case, the address order may be reversed, the capture may be missing a frame, or the password may be wrong. This troubleshooting order reflects the real dependencies in the derivation. Record each attempt and its result in your lab notes, and keep the password as a dummy value throughout. The exercise is educational and must be labelled as an educational reimplementation, not a production tool.

Finally, change the SSID while keeping the password the same and compute a second PMK. It should differ, demonstrating the role of the salt. Then change the password while keeping the SSID and observe a different PMK again. These two comparisons make the inputs concrete and explain why both the network name and the password matter. All activity must remain in your isolated lab.

## 9. Common mistakes

A common mistake is saying the PMK encrypts data. It does not; operational keys derived from it encrypt data.

Another mistake is assuming the PMK is the same on every connection. In Personal mode it is derived once from the password and SSID, but the session keys change because of the nonces.

A third mistake is forgetting the SSID in an offline derivation. It is a required input, and a wrong value produces a wrong PMK. Case and spelling both matter, so copy the name from the beacon rather than typing it from memory.

A fourth mistake is concluding that a network is enterprise simply because it shows EAPOL frames. Every protected WiFi network uses EAPOL for the four-way handshake. Enterprise mode is identified by 802.1X identity exchanges and by the authentication suite advertised in the RSN element, not by the presence of EAPOL alone.

## References

- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Aircrack-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=aircrack-ng. Accessed 2026-11-25.
- Wireshark Documentation, "EAPOL" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/e/eapol.html. Accessed 2026-11-25.
- RFC 2898, "PKCS #5: Password-Based Cryptography Specification Version 2.0" — B. Kaliski, IETF, 2000. https://www.rfc-editor.org/rfc/rfc2898. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
