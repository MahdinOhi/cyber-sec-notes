---
title: Wireless Authentication on Linux
aliases:
  - WiFi Authentication
  - 802.11 Authentication Methods
tags:
  - wireless
  - authentication
  - security
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Wireless Authentication on Linux

> [!info]+ Key idea
>
> Wireless authentication answers two separate questions: who may join the network, and how does a client know the network is legitimate. Personal mode handles the first weakly; enterprise mode with certificates handles both.

## 1. Fundamentals: two different questions

Wireless authentication is often discussed as if it were one thing, but it answers two distinct questions. The first is network-to-user authentication: does the network know that this client is allowed to join? The second is user-to-network authentication: does the client know that this access point is the legitimate network it intends to join? Confusing these leads to insecure designs. A network can prove that a client knows a password while doing nothing to prove its own identity, which is exactly the situation in WPA2-Personal.

There are two broad approaches. Personal mode uses a pre-shared key that every client knows. The four-way handshake proves that a client knows the key, but anyone who knows it can also impersonate the access point, as described in [[Four-Way-Handshake]] and [[Evil-Twin-Linux]]. Enterprise mode uses 802.1X with a RADIUS server, giving each user a distinct identity and allowing mutual authentication with certificates, as described in [[802.1X-Linux]] and [[RADIUS-Linux]].

Open networks provide no authentication at all, so neither the network nor the user is verified at the radio layer and any traffic not protected by the application is exposed. Anyone may associate, and there is no encryption. Captive portals, which show a login page after association, are not a security control because the network association itself is unauthenticated and the portal traffic can often be bypassed. This distinction matters when assessing public WiFi. The protocol generations are covered in [[WEP-Linux]] through [[WPA3-Linux]].

> [!warning]+ Authorized lab only
>
> Configure authentication methods only on an access point you own with dummy identities. Never test authentication against third-party networks or use real credentials.

## 2. History of authentication methods

Early 802.11 used open authentication at the MAC layer, which was essentially a formality, or shared-key authentication with WEP, which leaked information about the key. Both were inadequate. WEP also introduced the idea of a network access password, but its weaknesses made the whole scheme unusable. WPA and WPA2 kept open MAC-layer authentication and moved real security into the RSN exchange, where the four-way handshake proves knowledge of a key without sending it. This design is still used today.

Enterprise authentication was added through 802.1X and EAP methods. EAP-TLS uses certificates on both sides and provides mutual authentication. Tunneled methods such as PEAP and EAP-TTLS create a protected tunnel and then authenticate inside it, often with a password. Each method has a different security profile, and configuration details such as server certificate validation are more important than the method name. WPA3 introduced SAE to improve Personal authentication without a server, described in [[SAE]].

The progression shows a consistent theme: proving possession of a shared secret is weaker than proving an identity with a certificate, and mutual authentication is stronger than one-way authentication. Understanding the theme helps when evaluating a new method or a configuration.

## 3. Technical internals: how authentication and encryption relate

Authentication and encryption are separate controls. Authentication decides who may join; encryption protects the traffic after joining. A network can be encrypted but not authenticated in the strong sense: WPA2-Personal encrypts data but does not prove the access point's identity. It can also be authenticated but weakly encrypted: open networks with a captive portal identify users at the application layer but provide no radio encryption. Both controls are needed.

In Personal mode, the pre-shared key feeds the PMK, the four-way handshake derives session keys, and CCMP or GCMP encrypts data. The client knows the key but has no way to verify that the access point is the intended one beyond the fact that it knows the same key. In Enterprise mode, the EAP exchange establishes the master key with a server whose certificate the client can verify. That same verification gives the client confidence in the network's identity. The keys then protect data in the same way. See [[PMK]] and [[Wireless-Encryption-Linux]].

MAC-layer filtering is sometimes mentioned as authentication. It uses a list of allowed hardware addresses, but addresses are visible in the clear and easy to copy, so it is not a meaningful authentication control. It should not be relied on, though it can be a small inconvenience against casual users. The BSSID and client addresses are explained in [[BSSID]].

### 3.1 EAP methods compared

| Method | Credentials | Mutual authentication | Notes |
|---|---|---|---|
| EAP-TLS | Client and server certificates | Yes | Strong, requires certificate management |
| PEAP | Server certificate plus password | Yes if server certificate is validated | Common in enterprises |
| EAP-TTLS | Server certificate plus inner method | Yes if validated | Flexible inner authentication |
| SAE | Password in WPA3-Personal | Password-based | Resists offline guessing |

The table is a summary; exact behaviour depends on configuration. The most important line to remember is that mutual authentication depends on validating the server certificate. A client configured to trust any server certificate loses the identity check, which is a common misconfiguration.

### 3.2 Authentication state and the handshake

A client passes through scanning, authentication, and association before the security handshake, as described in [[Management-Frames]] and [[IEEE-802.11-Linux]]. In an open network, reaching the associated state is enough for data to flow. In a secured network, the RSN handshake must complete first. In an enterprise network, the 802.1X exchange must also complete before the port is authorized. Reading a capture in this order makes the frame sequence clear.

## 4. Practical: observing authentication on Linux

The following commands identify the authentication mode of a network and the methods used in a capture.

```bash
# Show the security suite of an association
iw dev wlan0 link

# Extract RSN authentication suites from beacons
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid -e wlan.rsn.akms.type
```

The authentication suite distinguishes PSK from 802.1X and from SAE. A PSK suite indicates Personal mode, 802.1X indicates Enterprise, and SAE indicates WPA3-Personal. Confirm with the access point configuration where possible.

```bash
# Distinguish identity frames from key frames in a capture
tshark -r enterprise_lab.cap -Y 'eapol' \
  -T fields -e frame.number -e eapol.type
```

Enterprise captures show EAP identity and authentication frames before the four-way handshake. Personal captures show only key frames. This is the clearest way to tell the modes apart from a capture alone.

On a Linux client, wpa_supplicant handles authentication. Its configuration selects the key management mode and the EAP method. Use dummy identities in the lab and check the documented configuration file for the exact syntax, because options differ between versions. Verify the result with `iw dev wlan0 link` rather than assuming the configuration took effect.

> [!tip]+ Test the negative case
>
> A good lab checks that the client rejects a wrong server certificate. A configuration that accepts any certificate is insecure even if it succeeds, so the failed test is the meaningful one.

## 5. Security analysis: common failures

The most common failure is weak Personal authentication. A short pre-shared key can be recovered offline from a captured handshake, as described in [[Wordlist-Based-Auditing]]. The mitigation is a long random key or a move to WPA3 with SAE, described in [[SAE]]. The second failure is missing network identity. In Personal mode a client cannot verify the access point, which enables evil twin attacks, described in [[Evil-Twin-Linux]].

The third failure is poor certificate validation in Enterprise mode. If the client does not verify the server certificate, a rogue access point can present any certificate and collect credentials. This is a configuration problem, not a protocol flaw, and it is common because validating certificates requires a trusted certificate authority and correct configuration. The fourth failure is permitting legacy methods for compatibility, which creates downgrade opportunities. The defense programme is in [[Wireless-Defense-Linux]].

Detection focuses on behaviour around authentication: repeated failures, unexpected authentication suites in beacons, and rogue access points. A monitoring system can compare observed RSN elements with the expected configuration and alert on differences. This is described in [[Wireless-Monitoring]].

## 6. Advanced: identity management and roaming

Enterprise authentication ties network access to an identity, which allows policy and accountability. Access can be granted based on group membership, device type, or certificate status, and revoked when a user leaves. This is a major operational advantage over a shared key, which cannot be revoked for one person without changing it for everyone. The identity systems live outside the radio protocol, in directories and certificate authorities, and are covered in identity management material and in `03-Network-Security/Wireless-Security/`.

Roaming adds complexity. When a client moves between access points, it should not repeat a full authentication each time. PMK caching and fast roaming mechanisms let the client reuse key material, as described in [[PMK]]. This improves performance but means that a key remains valid across several access points, which is a trust consideration. A lab with two access points can demonstrate the difference between a full authentication and a cached reconnection by comparing the EAP frames in a capture.

For automation, a script can configure a test client, attempt association, and record whether authentication succeeded and which suite was used. This is a useful regression check when changing authentication settings. Keep identities as dummy values and restrict permissions on any local credential file. Validate tool output before treating a test as passed, because output varies across versions.

## 7. Worked lab scenario

Configure a lab access point first with WPA2-Personal and a long dummy key. Associate a client and capture, confirming that only key frames appear. Then reconfigure with WPA2-Enterprise using a local RADIUS server and a dummy identity, and capture again. This time confirm that EAP identity frames precede the key frames. Next, deliberately misconfigure the client to skip server certificate validation and show that it accepts a wrong certificate, then restore validation and confirm rejection. Record each observation with commands and actual values, never with invented output. All identities and certificates must be test-only, and the server must stay isolated.

## 8. Network identity and why names fail

A recurring theme in wireless security is that the network name is not an identity. The SSID is a label chosen by whoever configures the access point, and it can be copied by anyone, as described in [[SSID]]. A client that identifies a network only by its name has no way to tell the real network from an impersonation. This is why authentication must prove identity cryptographically, not through a human-readable string.

In Personal mode the shared key provides a weak form of identity: an access point that knows the key is probably the one you configured. But because every user also knows the key, any user can impersonate the access point. This is a structural limitation, not a matter of key length. In Enterprise mode with EAP-TLS, the client verifies a server certificate signed by a trusted authority. An attacker without the corresponding private key cannot produce a valid certificate for the network, so the client rejects the fake. This is the strongest answer to the evil twin problem described in [[Evil-Twin-Linux]].

For a lab, demonstrating both cases is valuable. Connect a client to a Personal network and show that it associates to a second access point with the same name and key. Then connect it to an Enterprise network with certificate validation and show that it refuses the second access point when the certificate is wrong. The contrast makes the abstract idea of network identity concrete. Keep both access points as owned equipment and use dummy certificates.

A related issue is that users often ignore warnings. A client may allow a user to accept a mismatched certificate, which defeats the control. In an enterprise, policy should prevent users from overriding certificate checks. In a lab, note whether your client offers such an override and document it as a finding, because a control that can be bypassed by a single click is weaker than it appears.

## 9. Choosing an authentication design

Selecting an authentication design means balancing security, cost, and manageability. A home or small lab can use WPA2-Personal with a strong key or WPA3-Personal with SAE. This is simple and requires no server, but it gives no network identity proof and no per-user revocation. It is the right choice for a simple owned lab where those limitations are acceptable. The offline attack against WPA2-Personal is mitigated by key strength, and WPA3-SAE removes it.

An organisation should use WPA2-Enterprise or WPA3-Enterprise with 802.1X. This requires a RADIUS server, certificates, and client configuration, which is more work but gives per-user identities, revocation, and mutual authentication. The strongest configuration uses EAP-TLS with client certificates and validates the server certificate on every client. Tunneled password methods are easier to deploy but depend on password quality and correct validation. These are operational decisions with direct security consequences, summarised in [[Wireless-Defense-Linux]].

For a mixed environment, the weakest supported method determines the real security. A network that permits both modern certificates and an old password method can be attacked through the old method. A network that supports both WPA2 and WPA3 in transition mode is weaker than a pure WPA3 network, as described in [[WPA3-Limitations]]. The principle is always to inventory clients, remove those that require obsolete methods, and configure a single strong mode.

An auditor should record the observed authentication suite, the supported EAP methods, and whether server validation is enforced. These are verifiable facts. A finding such as "clients do not validate the server certificate" is more useful than a generic statement that WiFi is insecure, because it points to a specific fix. This evidence-based approach is expected in professional reports and aligns with the standards referenced in `03-Network-Security/Wireless-Security/`.

## 10. Common mistakes

A common mistake is calling a captive portal an authentication control. It does not secure the radio link or prevent association.

Another mistake is treating a shared password as proof of network identity. Anyone who knows it can impersonate the network.

A third mistake is assuming enterprise mode removes the four-way handshake. It still runs after 802.1X succeeds.

## References

- IEEE Standard for Local and Metropolitan Area Networks, "Port-Based Network Access Control," IEEE 802.1X-2020. https://standards.ieee.org/ieee/802.1X/6795/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi Protected Access 3" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa3. Accessed 2026-11-25.
- wpa_supplicant documentation, "Configuration file" — hostapd and wpa_supplicant project, 2.x. https://w1.fi/cgit/hostap/plain/wpa_supplicant/wpa_supplicant.conf. Accessed 2026-11-25.
- Wireshark Documentation, "EAPOL" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/e/eapol.html. Accessed 2026-11-25.
- RFC 5216, "The EAP-TLS Authentication Protocol" — D. Simon et al., IETF, 2008. https://www.rfc-editor.org/rfc/rfc5216. Accessed 2026-11-25.
