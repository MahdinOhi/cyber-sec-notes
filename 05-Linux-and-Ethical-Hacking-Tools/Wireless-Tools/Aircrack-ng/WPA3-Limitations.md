---
title: WPA3 Limitations
aliases:
  - WPA3 Constraints
  - WPA3 Auditing Limits
tags:
  - wireless
  - aircrack-ng
  - wpa3
  - sae
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# WPA3 Limitations

> [!info]+ Key idea
>
> WPA3-Personal replaces the PSK handshake with SAE, which resists the offline dictionary attack that works against WPA2. It is not a universal upgrade: compatibility, transition mode, and implementation quality all limit what WPA3 delivers in practice.

## 1. Fundamentals

WPA3 is the successor to WPA2, introduced by the Wi-Fi Alliance in 2018. The Personal variant uses SAE (Simultaneous Authentication of Equals), standardised for this use in IEEE 802.11-2016 amendments and RFC 8110 for OWE. SAE is a password-authenticated key exchange based on a Dragonfly-like exchange. Its important property is that an observer of a single exchange cannot test password guesses offline, because every guess requires an active exchange with the peer.

The Enterprise variant builds on 802.1X with stronger key derivation and, in the WPA3-Enterprise 192-bit profile, stricter cryptographic requirements.

> [!warning]+ Authorized lab only
>
> Any lab work involving WPA3 must use an access point you own and generated credentials. Do not attempt to capture or interfere with third-party wireless networks.

## 2. What SAE changes

In WPA2-Personal, the passphrase and SSID are converted directly into a PMK, and the four-way handshake exposes a verifier. In SAE, both parties exchange commits and confirms derived from a secret element. A passive observer cannot verify a guessed password from the captured exchange. An attacker must interact with the access point for each guess, which allows rate limiting and detection.

This is a fundamental security improvement, not a minor parameter change. It means the wordlist workflow in [[Wordlist-Based-Auditing]] does not apply to a WPA3-Personal network. Aircrack-ng cannot recover a WPA3 passphrase from a captured SAE exchange using the WPA2 method.

## 3. Limitations in practice

### Transition mode

Many access points support WPA2/WPA3 transition mode so older clients can connect. In this mode the network advertises both AKMs, and clients may negotiate WPA2. An attacker can target the weaker WPA2 path and capture a traditional four-way handshake, as described in [[WPA2-Security]]. The network is only as strong as the weakest accepted AKM.

For a lab audit, inspect the RSN information element in beacon frames:

```bash
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.ssid -e wlan.rsn.akms.type
```

Multiple AKM values indicate transition mode. The report should state which mode the client actually used, not merely what the access point advertises.

### Compatibility

Older clients, many IoT devices, and some embedded systems do not support SAE. Enabling WPA3-only mode can break them. A migration plan must inventory clients before enforcing WPA3, with guest and IoT networks segmented separately.

### Implementation quality

SAE is secure as a protocol, but implementations have had bugs. Errors in commit validation, insecure random number generation, or downgrade handling can weaken the exchange. Firmware updates and vendor advisories matter as much as protocol choice. This is a general lesson from `04-Cryptography/`: the algorithm and the implementation are separate security claims.

### Management frames

WPA3 requires Protected Management Frames. This protects deauthentication and disassociation frames from forgery, as described in [[Protected-Management-Frames]]. It improves resilience against attacks that force clients to re-associate to capture a handshake. However, PMF must be correctly configured on both access point and client.

### OWE is not WPA3-Personal

Opportunistic Wireless Encryption (OWE), standardised in RFC 8110, encrypts open networks without authentication. It is branded as WPA3 Enhanced Open, but it does not provide a passphrase or user identity. An attacker can still create a rogue access point, as described in [[Evil-Twin-Linux]]. OWE protects against passive eavesdropping, not impersonation.

## 4. What an auditor can verify

A WPA3 lab assessment should answer:

1. Which AKM suite is advertised in beacons, and is WPA2 accepted?
2. Is PMF required or capability-only?
3. Does the client associate using SAE, confirmed by EAPOL frame analysis?
4. Are management frames protected?
5. Is the access point firmware current?

Useful commands:

```bash
# Beacon RSN information
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' -T fields -e wlan.rsn.capabilities.mfpc -e wlan.rsn.capabilities.mfpr

# EAPOL exchange count
tshark -r lab_capture-01.cap -Y 'eapol' -T fields -e frame.number -e wlan.eapol.key.key_info
```

Interpretation is version-dependent: verify field names with the Wireshark display filter reference for your installed version. [[Capture-Analysis]] gives a fuller method for field-level verification.

## 5. Security analysis

The main defensive benefit of WPA3-Personal is removing offline password verification. This raises the cost of attacking a strong passphrase dramatically. It does not make a weak password strong in every sense: an attacker can still perform online guessing, phishing, or exploit a transition mode downgrade.

For enterprise networks, WPA3-Enterprise with 802.1X removes the shared network secret entirely. That changes the attack surface from "recover one PSK" to "compromise an individual credential", which is a smaller and more controllable problem.

Auditors should report WPA3 configuration precisely:

- WPA3-only with PMF required is the strongest common Personal configuration.
- WPA2/WPA3 transition mode retains WPA2's offline guessing weakness for clients that choose WPA2.
- WPA3-Enterprise with certificate validation is stronger again, but depends on PKI quality, described in `04-Cryptography/Asymmetric-Cryptography/Public-Key-Infrastructure.md`.

## 6. Troubleshooting

| Symptom | Likely cause | Correction |
|---|---|---|
| Older client cannot connect | No WPA2 support in WPA3-only mode | Segment the client onto a separate controlled SSID |
| Tool reports WPA2 handshake on a WPA3 AP | Transition mode selected by client | Check AKM negotiation and enforce WPA3-only if all clients support it |
| PMF required breaks association | Client lacks 802.11w | Use capability mode during migration |
| No offline attack possible | Expected with SAE | Verify SAE usage instead of forcing a WPA2 workflow |

## 7. Advanced topics

SAE uses finite-field or elliptic-curve cryptography to perform a password-authenticated exchange with forward secrecy. The details are covered in `04-Cryptography/Asymmetric-Cryptography/Diffie-Hellman-Key-Exchange.md` and `04-Cryptography/Asymmetric-Cryptography/Elliptic-Curve-Mathematics.md`. The important engineering point is that a passive attacker gains no verifier, and an active attacker must perform a distinguishable exchange for every guess.

Post-quantum considerations are also relevant. Symmetric primitives used by Wi-Fi are comparatively resistant to quantum attacks, but key exchange in SAE and enterprise EAP methods deserves review as standards evolve. Treat vendor guidance and standards updates as time-sensitive.

## 8. Summary

WPA3-Personal with SAE resists offline dictionary attacks and requires PMF. Its practical limitations are transition-mode downgrade, client compatibility, implementation quality, and the fact that OWE provides encryption without authentication. Auditors should verify the negotiated AKM and PMF settings rather than relying on the access point's advertised feature list.

## Knowledge check

1. Why does SAE prevent offline password testing?
2. How can transition mode undermine WPA3 security?
3. What does OWE provide, and what does it not provide?

## Related notes

- [[WPA2-Security]]
- [[Wordlist-Based-Auditing]]
- [[Handshake-Concepts]]
- [[Protected-Management-Frames]]
- [[Evil-Twin-Linux]]
- [[Wireless-Defense-Linux]]

## References

- [RFC 8110: Opportunistic Wireless Encryption](https://www.rfc-editor.org/rfc/rfc8110) — IETF, 2017. Accessed 2026-11-25.
- [Wi-Fi Alliance: WPA3](https://www.wi-fi.org/discover-wi-fi/security) — Wi-Fi Alliance, current. Accessed 2026-11-25.
- [IEEE 802.11-2020: Wireless LAN Medium Access Control and Physical Layer Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2020. Accessed 2026-11-25.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-25.
- [Aircrack-ng Documentation](https://www.aircrack-ng.org/) — Aircrack-ng project, current. Accessed 2026-11-25.
