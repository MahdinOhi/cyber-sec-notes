---
title: WPA2 on Linux
aliases:
  - WPA2 Security
  - IEEE 802.11i
  - RSN
tags:
  - wireless
  - security
  - wpa2
  - ccmp
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# WPA2 on Linux

> [!info]+ Key idea
>
> WPA2 is the IEEE 802.11i security framework using AES-based CCMP and a four-way handshake. It remains widely deployed, but a pre-shared key can be tested offline from a captured handshake, which is why key quality and configuration matter.

## 1. Fundamentals: what WPA2 is

WiFi Protected Access 2, shortened to WPA2, is the implementation of the IEEE 802.11i security amendment ratified in 2004. It replaced the interim WPA protocol and remains the most widely deployed wireless security standard. WPA2 uses the Counter Mode with Cipher Block Chaining Message Authentication Code Protocol, abbreviated CCMP, which is based on the Advanced Encryption Standard (AES). CCMP provides both confidentiality, so an observer cannot read the data, and integrity, so a frame cannot be modified without detection.

WPA2 exists in two modes. WPA2-Personal, also called WPA2-PSK, uses a pre-shared key that is configured on the access point and every client. WPA2-Enterprise uses 802.1X with a RADIUS server to authenticate each user or device individually, as described in [[802.1X-Linux]] and [[RADIUS-Linux]]. The Personal mode is the one relevant to the classic Aircrack-ng workflow: an attacker who records the four-way handshake can test password guesses offline without interacting with the network again. That workflow is explained in [[Handshake-Concepts]].

The handshake itself derives fresh session keys from the master key. It proves that both sides know the master key, derives the pairwise key hierarchy, and distributes the group key used for multicast and broadcast traffic. The key components are described in [[PMK]], [[PTK]], and [[GTK]]. Understanding WPA2 is therefore central to both defending a wireless network and auditing one you own.

> [!warning]+ Authorized lab only
>
> Capture handshakes and test passwords only against an access point you own or a prepared capture with dummy credentials. Never target third-party networks or use real passwords or leaked wordlists.

## 2. History and adoption

The need for WPA2 arose from the failures of WEP and the compromises of WPA. WEP used RC4 with a short initialization vector and a linear integrity check, and it was broken soon after publication. WPA fixed specific flaws with TKIP but kept RC4 because old hardware could support it with a firmware update. The IEEE 802.11i amendment provided the permanent solution: a clean design built around AES and a formal authentication and key management framework. The WiFi Alliance branded the full implementation as WPA2.

Adoption was driven by certification requirements and by the phase-out of WPA. Equipment from roughly 2006 onward generally supports WPA2, and it became the default on most home routers. WPA2 remained the standard for nearly two decades, which is why it is still encountered everywhere. Its successor, WPA3, addresses the weak password problem with SAE, described in [[WPA3-Linux]]. Understanding WPA2 remains essential because many networks still use it and because WPA3 retains much of the same underlying framework.

A related amendment, 802.11w, added protection for a subset of management frames, which WPA2 did not originally provide. WPA2 without 802.11w is vulnerable to deauthentication attacks, as described in [[Deauthentication-Linux]]. The certification programme later required management frame protection in some configurations, but many older networks do not enable it.

## 3. Technical internals: the security suite

WPA2 defines a suite of algorithms negotiated through the RSN information element in beacons and probe responses. The element lists the authentication and key management suite, the pairwise cipher, the group cipher, and capabilities such as management frame protection. A client and access point agree on a suite during association. The relevant ciphers and management options are summarised below.

| Component | WPA2 default | Purpose |
|---|---|---|
| Authentication and key management | WPA-PSK or 802.1X | Establishes the master key |
| Pairwise cipher | CCMP with AES | Protects unicast traffic |
| Group cipher | CCMP with AES | Protects multicast and broadcast |
| Integrity | CBC-MAC within CCMP | Detects modification |
| Replay protection | Packet number | Prevents frame replay |
| Management frame protection | Optional 802.11w | Protects selected management frames |

CCMP combines counter mode encryption with a cipher block chaining message authentication code. Counter mode provides confidentiality, while the message authentication code provides integrity. The combination is an authenticated encryption mode, which is the modern standard approach. Each frame carries a packet number that is used both to derive a per-frame key and to prevent replay. A receiver discards frames whose packet number is not greater than the last one seen. This is the mechanism that WEP lacked, as described in [[WEP-Linux]].

### 3.1 The four-way handshake in brief

After association, the access point and client exchange four EAPOL frames. The access point sends a nonce, the client derives the pairwise key and sends its own nonce with a integrity check, the access point confirms and installs the keys, and the client confirms with a final message. The nonces are random values that ensure the derived keys are unique to the session. The full step-by-step exchange is in [[Four-Way-Handshake]]. Once the handshake completes, data frames are encrypted with the pairwise key, and broadcast frames use the group key.

A crucial detail for auditing is that the message integrity check in the handshake is computed from the pre-shared key and the exchange values, but the pre-shared key itself is never sent. An observer who records the four frames has enough information to test guesses offline: for each candidate password, the observer derives the keys and checks whether the integrity value matches. This is the entire basis of the wordlist attack described in [[Wordlist-Based-Auditing]]. Capturing a handshake is not the same as recovering the password.

### 3.2 Group key handshake

The group key is distributed through a separate two-frame handshake. The access point sends a new group nonce and key, and the client acknowledges. This happens when a client joins or leaves, and periodically when the group key is renewed. Analysts sometimes confuse these frames with the four-way handshake. Distinguishing them matters because only the four-way handshake contains the material needed for the offline pre-shared key test. The group key handshake is described in detail in [[GTK]].

## 4. Practical: identifying and capturing WPA2 on Linux

The following commands inspect WPA2 configuration and capture a handshake on your own lab access point. They assume a monitor-mode interface prepared as described in [[Airmon-ng]] and a client you control.

```bash
# Show the security suite of the current association
iw dev wlan0 link

# Inspect the RSN element in beacons
tshark -r lab_capture-01.cap -Y 'wlan.fc.type_subtype == 8' \
  -T fields -e wlan.bssid -e wlan.rsn.akms.type -e wlan.rsn.pairwise
```

The `iw dev wlan0 link` command reports the connected network's security, such as WPA2 with CCMP. The tshark command extracts the authentication and key management type and the pairwise cipher from the RSN element. These fields tell you whether the network is WPA2-Personal with CCMP rather than relying on the name.

```bash
# Capture on the lab channel, filtered to the lab BSSID
sudo airodump-ng wlan0mon --bssid 00:11:22:33:44:55 -c 6 -w wpa2_lab
```

Replace the sample BSSID with your own access point's address. The `-c` option locks the channel, and `-w` sets the output prefix. Airodump-ng shows whether a four-way handshake was captured in its status area. Do not rely on the file alone; verify with tshark as shown below. See [[Airodump-ng]] for the full column explanations.

```bash
# Verify that four EAPOL frames are present
tshark -r wpa2_lab-01.cap -Y 'eapol' -T fields -e frame.number -e eapol.type | sort -k 2
```

Four EAPOL key frames are normally required for a usable handshake capture. If fewer are present, the capture is incomplete and an offline test will fail. This is the most common capture problem and is discussed in [[Capture-Quality]].

> [!tip]+ Verify before interpreting
>
> Always confirm that the capture contains the full handshake and that the RSN element advertises WPA2. A capture with only a beacon and data frames is not enough for an offline password test. See [[Handshake-Concepts]].

## 5. Security analysis: strengths and real weaknesses

WPA2 with CCMP is cryptographically strong when configured well. The main security problem is not the cipher but the pre-shared key. Because all users share one password in Personal mode, a weak password can be recovered offline from a captured handshake. The attacker needs only one passive capture, which is nearly undetectable. Once the key is known, the attacker can join the network and read traffic. Mitigation is a long, random key or migration to WPA3 with SAE, described in [[SAE]].

A second weakness is the absence of management frame protection in many deployments. Without it, an attacker can deauthenticate clients and cause repeated reconnections, which not only disrupts service but also produces fresh handshakes for capture. The defense is to enable 802.11w where supported, discussed in [[Wireless-Defense-Linux]].

A third issue is WPS, the setup feature found on many home routers. WPS has known design weaknesses that can expose the network key. It should be disabled on any owned access point. This is part of the hardening checklist in [[Wireless-Defense-Linux]].

Detection of handshake capture is essentially impossible from the victim side, because capture is passive. The best defense is prevention: strong keys, modern protocols, and physical containment so that an attacker cannot sit within range unnoticed. Monitoring can detect the active steps that often accompany an attack, such as deauthentication floods, as described in [[Wireless-Monitoring]].

## 6. Advanced: enterprise WPA2 and key management

WPA2-Enterprise replaces the shared password with 802.1X authentication. The client and a RADIUS server establish a master key through an Extensible Authentication Protocol method, and the access point forwards the exchange without knowing the credentials. This gives each user or device a distinct session, supports revocation, and removes the offline guessing attack based on a shared password. The components are described in [[802.1X-Linux]] and [[RADIUS-Linux]].

The master key in enterprise mode is derived from the authentication exchange rather than from a pre-shared password. The four-way handshake still runs, but the offline wordlist attack against a shared key does not apply because there is no shared key to guess. An attacker would need to compromise the credentials or the server. This is a major security difference and a strong reason for organisations to use enterprise authentication. A lab that wants to demonstrate it must use dummy identities and an isolated server.

Key management also includes rekeying. The pairwise key is refreshed on reassociation and can be renewed periodically. The group key changes whenever membership changes, which prevents a departing client from continuing to read multicast traffic. Understanding these refreshes helps when interpreting a long capture: a second four-way handshake does not necessarily indicate an attack, because it may be a normal rekey. Correlate it with association and disassociation frames before drawing conclusions. See [[Capture-Analysis]].

For automation, a script can count EAPOL frame sequences in a capture and report how many distinct handshakes occurred. This is useful for measuring how often clients reconnect and for spotting abnormal patterns. Validate the frame order and treat any sequence that does not match the expected four frames as incomplete rather than assuming an attack.

## 7. Worked lab scenario

Configure your lab access point with WPA2-Personal, CCMP, and a long dummy pre-shared key. Record the BSSID, channel, and security suite. Associate one client and capture the exchange from a monitor-mode interface. Verify the RSN element in beacons and count the EAPOL frames. Deliberately disconnect the client and reconnect to produce a second handshake, then confirm that the nonces differ even though the password is the same. This demonstrates why each session has fresh keys. Finally, enable management frame protection if your hardware supports it and confirm the capability in the RSN element. Record only observed values and commands; do not invent output. All activity must stay inside your own lab.

## 8. Securing an access point against WPA2 weaknesses

The demonstrated weaknesses of WPA2 have clear mitigations that you can apply to an owned access point. The first is key strength. Because a captured handshake permits offline guessing, use a pre-shared key that is long and randomly generated. A key of twenty or more characters drawn from a wide character set makes a wordlist attack impractical. Replace any short or dictionary-based key, and change it if it may have been exposed. This is the single most effective control for WPA2-Personal.

The second mitigation is to enable management frame protection, described in [[Wireless-Defense-Linux]]. Without it, an attacker can deauthenticate clients and generate repeated handshakes. With it, forged teardown frames are rejected by clients that support the feature. Legacy clients may prevent it from being mandatory, so inventory your devices and remove those that cannot comply. The third mitigation is to disable WPS, which bypasses the strength of the key. The fourth is to use WPA2-Enterprise with 802.1X where possible, which removes the shared key entirely, as described in [[802.1X-Linux]].

The fifth mitigation is physical containment. Reduce transmit power so the signal does not extend far beyond the space you control. This limits how easily an attacker can sit within capture range without being noticed. It does not replace encryption, but it reduces exposure. Combine these settings with monitoring for unexpected BSSIDs and abnormal deauthentication rates, described in [[Wireless-Monitoring]]. Together they form a layered defense against every weakness demonstrated in this series.

After applying the settings, verify them rather than assuming they took effect. Read the RSN element in a fresh beacon to confirm the cipher and management frame protection capability. Confirm WPS is disabled in the access point interface. Associate a client and verify the suite with `iw dev wlan0 link`. Record the observed values as evidence that the hardening was applied, because a configuration change that was not verified is not a completed task.

## 9. Reading the RSN information element

The RSN element is the authoritative description of a network's security. It contains a version field, the group data cipher, the pairwise cipher list, the authentication and key management list, and capability flags. In a WPA2 network the group and pairwise ciphers are normally CCMP, and the key management is WPA-PSK or 802.1X. The capability flags include management frame protection capable and required settings. Reading these fields tells you what the network actually permits, which can differ from what the administrator believes.

Wireshark exposes these as named fields, so a tshark query can extract them into a table. When auditing an owned lab, compare the element with the intended configuration. If pairwise TKIP appears alongside CCMP, the network is in mixed mode and permits a weaker suite. If management frame protection is only capable rather than required, a downgrade is possible. These are real configuration findings that can be reported and fixed, and they are more meaningful than the network name or the generation label.

## 10. Common mistakes

A common mistake is assuming WPA2 cannot be attacked because AES is strong. The cipher is strong, but a weak shared password undermines it completely.

Another mistake is confusing the group key handshake with the four-way handshake. Only the latter supports the offline pre-shared key test.

A third mistake is leaving WPS enabled on an owned access point. It bypasses much of the benefit of a strong key.

## References

- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" and "Aircrack-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi Protected Access 2" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa2. Accessed 2026-11-25.
- Wireshark Documentation, "IEEE 802.11" display filter reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/w/wlan.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
