---
title: SAE
aliases:
  - Simultaneous Authentication of Equals
  - Dragonfly Handshake
tags:
  - wireless
  - security
  - wpa3
  - key-exchange
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SAE

> [!info]+ Key idea
>
> Simultaneous Authentication of Equals is the password-based key exchange used by WPA3. It resists offline dictionary attacks because an observer cannot test guesses from a recording alone.

## 1. Fundamentals: what SAE is

Simultaneous Authentication of Equals, shortened to SAE, is a password-authenticated key exchange used by WPA3-Personal, meaning it uses a password to establish a key while proving knowledge of it through an interactive exchange rather than a static verifier. Its purpose is to establish a Pairwise Master Key between a client and an access point without exposing information that would let an observer test password guesses offline from a recording, which was the central weakness of the earlier pre-shared key approach. It replaced the pre-shared key derivation used in WPA2-Personal, which was vulnerable to exactly that attack. The protocol is sometimes called the dragonfly handshake, an informal name from its design origin described in RFC 7664. The WPA3 context is in [[WPA3-Linux]].

The key property of SAE is that both parties contribute random values to the exchange, and the messages they send do not act as a verifier for a guessed password. In WPA2, the four-way handshake included an integrity check that let an attacker test guesses offline. In SAE, a guess cannot be checked without performing a fresh interaction with the other party. This makes passive capture useless for password recovery and forces an attacker into online guessing, which is slow and detectable. The comparison is developed in [[Handshake-Concepts]] and [[WPA3-Limitations]].

SAE still produces a Pairwise Master Key, described in [[PMK]], and the familiar four-way handshake still runs afterward to derive operational keys, described in [[Four-Way-Handshake]]. What changed is how the master key is established, not what happens afterward. Keeping this distinction clear prevents the common mistake of assuming WPA3 has no handshake at all.

> [!warning]+ Authorized lab only
>
> Configure SAE only on an access point you own with dummy passwords. Never attempt to attack a third-party WPA3 network or use real credentials.

## 2. History and standardisation

SAE originated in the IEEE 802.11s mesh networking work and was later adapted for WiFi infrastructure security. RFC 7664 describes a generic form of the exchange. The WiFi Alliance adopted SAE as the foundation of WPA3-Personal in 2018. The choice was driven by the well-known weakness of WPA2-Personal: a captured handshake allowed unlimited offline password guesses. SAE was designed specifically to remove that capability.

Early implementations of SAE in WPA3 transition mode had a downgrade issue, where an attacker could steer a WPA3-capable client to WPA2 by forging information elements, because management frame protection was not yet enforced during transition. This was a real limitation and is discussed in [[WPA3-Limitations]]. Later guidance requires WPA3-only mode and protected management frames for the full benefit. A later refinement to SAE improved the way values are mapped into the mathematical group, strengthening resistance to certain attacks.

Understanding this history matters because many networks still run transition mode. A network that advertises both PSK and SAE is not a pure WPA3 network, and an auditor must not claim that it has all the benefits of WPA3. The distinction is a common source of overstated security claims.

## 3. Technical internals: the exchange

SAE uses elements of a mathematical group, either a finite field or an elliptic curve, depending on the implementation. Both sides derive a shared value from the password and exchange commitments that hide their contributions. After the commit phase, they exchange confirmation messages that prove they derived the same value. Only after confirmation is the Pairwise Master Key established.

```mermaid
flowchart TD
    P["Shared password"] --> C["Commit exchange with random contributions"]
    C --> CF["Confirm exchange proving equal result"]
    CF --> PMK["Pairwise Master Key established"]
    PMK --> HS["Four-way handshake derives session keys"]
```

The diagram shows the sequence. The password is an input to the commit exchange, but the messages do not reveal it. The confirmation phase proves both sides reached the same result without exposing a verifier that would let an observer test guesses. The PMK then feeds the standard four-way handshake.

### 3.1 Resistance to offline guessing

In WPA2-Personal, an observer of the handshake can compute an integrity check from a guessed password and compare it with the recorded value. In SAE, the observer sees commitments and confirmations but cannot recompute them from a guessed password alone, because they depend on the other party's secret random contribution. Each guess would require a new exchange with the access point. This is the fundamental difference and the reason SAE is a major improvement.

### 3.2 Online guessing and rate limiting

SAE does not make online guessing impossible, because an attacker who is willing to interact repeatedly with the network can still try candidate passwords one at a time. An attacker who repeatedly attempts authentication can test guesses, but each attempt requires a full exchange and can be rate limited. WPA3 implementations include mechanisms to slow repeated attempts and to detect clogging attacks. The effectiveness depends on the implementation and on the access point configuration. A long random password remains important, because a weak password can still be guessed eventually through online attempts. This is explained in [[WPA3-Limitations]].

### 3.3 Relation to the four-way handshake

After SAE establishes the PMK, the four-way handshake runs as usual to derive the PTK and distribute the GTK, as described in [[Four-Way-Handshake]]. A capture of a WPA3 association therefore contains both the SAE exchange and the four-way handshake. In an EAPOL frame listing, the SAE exchange appears as authentication frames before the key frames. Confusing the two leads to incorrect conclusions about what a capture contains.

## 4. Practical: identifying SAE on Linux

The following commands identify SAE in a lab capture and confirm that a network is in pure WPA3 mode rather than transition mode.

```bash
# Show the security suite of an association
iw dev wlan0 link

# Extract authentication and key management suites from beacons
tshark -r wpa3_lab.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid -e wlan.rsn.akms.type -e wlan.rsn.capabilities
```

SAE is identified by the authentication and key management type in the RSN element. A network advertising only SAE, with management frame protection required, is a pure WPA3-Personal network. A network advertising both PSK and SAE is in transition mode and is weaker. The capabilities field reveals the management frame protection setting.

```bash
# List EAPOL frame types to see authentication before the handshake
tshark -r wpa3_lab.cap -Y 'eapol' \
  -T fields -e frame.number -e eapol.type -e frame.time_relative
```

SAE authentication frames appear before the four-way handshake key frames. Seeing them confirms that the exchange occurred. Do not apply a WPA2 wordlist test to this capture; it will not produce a valid result, and claiming otherwise would be incorrect. See [[Wordlist-Based-Auditing]] for where that workflow does apply.

> [!tip]+ Confirm the mode first
>
> Before choosing an analysis workflow, confirm whether the network is WPA3-only, transition, or WPA2. The RSN element tells you, and the answer determines which attacks are even applicable.

## 5. Security analysis: strengths and limits

SAE's strength is the elimination of offline password guessing from a passive capture. This is a substantial improvement for Personal networks, where weak passwords are common. Combined with mandatory management frame protection in a pure WPA3 network, it also reduces deauthentication attacks, described in [[Deauthentication-Linux]].

Its limits are equally important. SAE does not make a weak password strong against online guessing, it does not protect against misconfiguration, and it does not stop an evil twin that uses enterprise authentication with a certificate a client wrongly trusts. Transition mode can reintroduce WPA2 weaknesses. Implementation bugs are possible, which is why firmware updates matter. These limits are documented in [[WPA3-Limitations]] and [[Wireless-Defense-Linux]].

From a detection standpoint, SAE itself does not create frames that reveal an attacker. Monitoring focuses on the surrounding behaviour: downgrade attempts that advertise unexpected suites, deauthentication floods, and rogue access points. These are described in [[Wireless-Monitoring]] and [[Rogue-Access-Points-Linux]].

## 6. Advanced: mathematical foundations and implementation

SAE derives its security from the hardness of a problem in a mathematical group. Implementations use either finite field groups or elliptic curve groups. Elliptic curves give equivalent security with smaller values, which is why they are common in modern implementations. The password is mapped into a group element, and both sides generate random values that are combined with it. The security proof relies on the difficulty of recovering those random values from the exchanged commitments.

A later refinement known as hash-to-element changed how the password is mapped into the group, improving resistance to certain attacks that exploited implementation details. This is an example of how a protocol can be mathematically sound but still need refinement when implemented. For a student, the lesson is that implementation details matter as much as the abstract design. Do not implement SAE yourself in any real system; use a maintained library and keep firmware updated.

For a lab, the focus should be on observing the properties rather than on implementing the mathematics. Capture a WPA3 association, identify the authentication frames, confirm that a four-way handshake follows, and verify that a WPA2 wordlist workflow cannot recover the dummy password from the capture. That negative result is a meaningful demonstration of SAE's value. If you want to explore the mathematics, use a teaching library in an isolated environment and label the code as educational.

Automation for SAE analysis is limited to classifying the mode from the RSN element and counting authentication frames. A script can report whether a network is WPA3-only or transition mode, which is a useful audit output. Validate the field values and state the Wireshark version you assumed, because field names change between releases.

## 7. SAE compared with a pre-shared key

The clearest way to understand SAE is to compare it directly with the pre-shared key exchange it replaced. In WPA2-Personal, the password and SSID are passed through a derivation function to produce the PMK. The four-way handshake then uses that PMK and produces an integrity check that an observer can verify against password guesses. A single passive capture is enough to begin an offline attack that can run as fast as the hardware allows. This is described in [[PMK]] and [[Wordlist-Based-Auditing]].

In WPA3-Personal with SAE, the password is an input to an interactive exchange. Both sides contribute random values, and the messages do not provide a verifier that can be checked offline. An attacker must interact with the access point for each guess, which is slow and can be detected. The PMK that results is then used in the same four-way handshake, so the latter part of the process is familiar. The change is entirely in how the master key is established.

This comparison explains why the Aircrack-ng workflow changes. Against a WPA2-Personal network, capturing a handshake is the key step. Against a WPA3-SAE network, the equivalent step does not yield material for offline testing, so the auditor moves to configuration assessment. Recording this difference in a lab report shows an understanding of protocol design rather than only of tool operation. See [[WPA3-Limitations]].

## 8. Worked lab scenario

Configure an access point you own with WPA3-Personal using SAE and a long dummy password. Connect a test client and capture the association. Identify the SAE authentication frames that precede the four-way handshake, and confirm from the RSN element that the network advertises SAE and management frame protection. Run a small wordlist test that contains the correct dummy password and several wrong guesses, and observe that the offline workflow does not recover the password from this capture. Record the commands and observed results without inventing output.

Next, switch the same access point to WPA2-Personal with the same dummy password and repeat the capture. This time the offline workflow should succeed with the correct guess. The contrast between the two results is a powerful demonstration of what SAE changes. Finally, configure WPA3 transition mode and observe that both PSK and SAE suites are advertised, then explain why this is weaker than pure WPA3. All work must remain in your isolated lab with dummy credentials, and no production identity system may be involved.

## 9. Deployment considerations

Deploying SAE in an owned lab requires attention to three practical details. First, the access point must support WPA3-Personal, and its firmware should be current because early implementations had known issues. Second, the client must support SAE; older devices will fail to associate or will fall back to WPA2 in transition mode. Third, management frame protection should be required where the hardware allows it, because it is what prevents the downgrade techniques that undermine transition mode. Verify each detail from the beacon and the association rather than from the product description.

Password choice still deserves care. A long random dummy password in the lab makes the demonstration realistic and reinforces the principle that SAE raises the cost of guessing but does not remove the need for good passwords. In production, this becomes a policy decision: enforce length and randomness, avoid reuse, and rotate credentials when exposure is suspected. These are identity management controls that sit above the radio protocol, described in [[Wireless-Authentication-Linux]].

For an enterprise that wants both strong personal authentication and network identity verification, WPA3-Enterprise with 802.1X is the stronger choice. It uses certificate-based server authentication so a client can reject a rogue access point, which SAE alone does not provide. The architecture is described in [[802.1X-Linux]]. A lab that compares Personal and Enterprise configurations demonstrates the difference between proving a shared secret and proving an identity.

Monitoring an SAE network focuses on the surrounding behaviour rather than on the exchange itself. Unexpected suite advertisements, deauthentication floods, and rogue BSSIDs are the signals of interest, as described in [[Wireless-Monitoring]]. A monitoring system should know the expected RSN configuration of the lab and alert when an observed beacon differs. This baseline approach works across protocol generations and is more robust than looking for a single attack signature.

## 10. Common mistakes

A common mistake is saying SAE removes the four-way handshake. It does not; the handshake still derives session keys.

Another mistake is treating transition mode as equivalent to pure WPA3. It is not, and downgrade is possible.

A third mistake is applying WPA2 offline analysis to a SAE capture. The verifier needed for that attack is not present.

## References

- RFC 7664, "Dragonfly Key Exchange" — S. Housley, IETF, 2015. https://www.rfc-editor.org/rfc/rfc7664. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi CERTIFIED WPA3" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa3. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Wireshark Documentation, "EAPOL" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/e/eapol.html. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Aircrack-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=aircrack-ng. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
