---
title: Four-Way Handshake
aliases:
  - WPA Four-Way Handshake
  - 802.11i Four-Way Handshake
tags:
  - wireless
  - security
  - handshake
  - keys
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Four-Way Handshake

> [!info]+ Key idea
>
> The four-way handshake proves both sides know the master key, derives fresh session keys, and installs them. Capturing it lets you test password guesses offline, but the handshake does not contain the password itself.

## 1. Fundamentals: why a handshake is needed

After a client associates with an access point, both sides share a master key but cannot yet exchange protected data. They need to derive fresh session keys, confirm that both sides actually know the master key, and agree on which ciphers to use. The four-way handshake accomplishes all three. It is defined in IEEE 802.11i and is used by WPA and WPA2, and it still derives the operational keys in WPA3 after the SAE exchange establishes the master key. The protocol generations are described in [[WPA-Linux]], [[WPA2-Linux]], and [[WPA3-Linux]].

The handshake consists of four EAPOL frames exchanged between the access point and the client. EAPOL stands for Extensible Authentication Protocol over LAN, a method for carrying authentication messages in Ethernet and 802.11 frames. Although the handshake frames are data frames at the 802.11 level, their bodies contain authentication messages rather than user traffic. This distinction is important when reading a capture, as described in [[Data-Frames]].

The master key is called the Pairwise Master Key, shortened to PMK, and is described in [[PMK]]. From it, the handshake derives the Pairwise Transient Key, shortened to PTK, which is the set of keys actually used for the session. It also delivers the Group Temporal Key, shortened to GTK, for multicast and broadcast traffic. These components are described in [[PTK]] and [[GTK]].

> [!warning]+ Authorized lab only
>
> Capture handshakes only from an access point you own or a prepared capture with dummy credentials. Never attempt to recover real passwords, and never interfere with third-party networks to force a reconnection.

## 2. History and role in the standard

The handshake was designed as part of IEEE 802.11i to solve a specific problem: how to turn a master key into working session keys while proving possession of the master key without revealing it. Earlier WEP had no real handshake, which was one reason it failed. WPA introduced the four-way handshake as an interim measure, and WPA2 carried it forward as part of the full RSN framework. The design was carefully analysed and has remained essentially unchanged, which is a sign of its soundness.

The handshake is distinct from the 802.1X authentication exchange. In enterprise mode, 802.1X first establishes the master key between the client and a RADIUS server, described in [[802.1X-Linux]]. The four-way handshake then runs between the client and the access point to derive session keys from that master key. In Personal mode, the master key is derived directly from the pre-shared key, so the four-way handshake is the only key exchange. Confusing the two is a common error, especially when reading a capture that contains both EAPOL identity frames and key frames.

## 3. Technical internals: the four messages

The handshake uses random values called nonces, a key confirmation field, and integrity checks. A nonce is a number used once, generated randomly, that makes the derived keys unique to the session. The access point's nonce is called ANonce and the client's nonce is called SNonce. The Exact derivation uses a pseudorandom function that combines the PMK, the nonces, and the MAC addresses of both parties. This is why the same password produces different keys on each association.

```mermaid
sequenceDiagram
    participant A as Access point
    participant C as Client
    A->>C: Message 1 with ANonce
    C->>A: Message 2 with SNonce and MIC
    A->>C: Message 3 with GTK and MIC
    C->>A: Message 4 with MIC
```

The diagram shows the four frames. Message 1 carries the access point's nonce. Message 2 carries the client's nonce and a integrity check. Message 3 carries the group key and another integrity check. Message 4 is the client's confirmation. After message 4, both sides install the keys and data frames can be encrypted.

### 3.1 Message 1: the access point's nonce

The access point sends its nonce, ANonce, along with the PMK identifier and the replay counter. At this point the client cannot yet verify the access point, but it has the information needed to derive the PTK because it knows the PMK, its own address, the access point's address, and now both nonces. The client derives the PTK immediately but does not install it yet.

### 3.2 Message 2: the client's nonce and integrity check

The client sends its nonce, SNonce, together with a message integrity check computed with the key confirmation key derived from the PTK. This is the first proof that the client knows the PMK. An attacker who does not know the PMK cannot produce a valid integrity check. The frame also identifies the client's security capabilities. If the client cannot derive a valid key, the exchange stops here.

### 3.3 Message 3: key installation and group key

The access point, now able to verify the client, sends the group key encrypted with the pairwise key hierarchy, plus its own integrity check and the security suite it selected. This message tells the client which suite is in use and delivers the group key for multicast and broadcast traffic. The client verifies the integrity check and installs the pairwise keys.

### 3.4 Message 4: final confirmation

The client sends a final integrity check confirming that the keys are installed. The access point verifies it and installs the keys as well. At this point the handshake is complete and data frames are protected. If any integrity check fails, the exchange is aborted and the client is disassociated. This is why a failed handshake is followed by repeated association attempts, which is a pattern visible in a capture.

### 3.5 The key confirmation key

The PTK is split into several components. One of them is the Key Confirmation Key, shortened to KCK, which is used only to compute integrity checks during the handshake. Another is the Key Encryption Key, shortened to KEK, used to encrypt the group key in message 3. The remaining parts are the temporal keys used to protect data. This separation means the keys used to prove possession during the handshake are not the same as the keys used to encrypt traffic. See [[PTK]] for the full hierarchy.

## 4. Capturing and verifying the handshake

The handshake is short and happens immediately after association. To capture it on your own lab, tune the interface to the access point's channel, filter by BSSID, and start a client association. If the client is already connected, a controlled deauthentication in the lab can force a new handshake, as described in [[Deauthentication-Linux]].

```bash
# Capture on the lab BSSID and channel
sudo airodump-ng wlan0mon --bssid 00:11:22:33:44:55 -c 6 -w hs_lab
```

Replace the sample BSSID with your own. Airodump-ng indicates in its display when a handshake is captured, but you should verify with tshark:

```bash
# Count EAPOL key frames in the capture
tshark -r hs_lab-01.cap -Y 'eapol' -T fields -e eapol.type -e frame.number | sort
```

You are looking for four EAPOL key frames in sequence. A capture with fewer than four is incomplete. Be aware that airodump-ng may mark a handshake as captured when it has enough of messages 2 and 3 for the offline test; the exact requirement depends on the tool version. For a teaching lab, aim for all four frames. See [[Handshake-Concepts]] and [[Capture-Quality]].

```bash
# Show key descriptors and nonces from the handshake
tshark -r hs_lab-01.cap -Y 'eapol' \
  -T fields -e frame.number -e wlan.eapol.key.nonce -e wlan.eapol.key.key_info
```

This shows the nonces and key information flags, letting you identify message 1 through message 4 by hand. Explain each frame in your notes rather than relying only on the tool label. This habit builds real understanding.

## 5. Security analysis: what a captured handshake reveals

A captured handshake contains the nonces, MAC addresses, and integrity checks. It does not contain the pre-shared key. However, for WPA2-Personal it contains enough information to test candidate passwords offline: for each guess, the attacker derives the PMK from the password and the network name, derives the PTK from the nonces and addresses, and checks whether the KCK reproduces the recorded integrity check. A match proves the guess. This is the basis of [[Wordlist-Based-Auditing]].

The distinction between capturing a handshake and recovering a password is fundamental. Capturing is passive and can be done by anyone in range of a client association. Recovering a password requires guess work and depends entirely on password quality. A strong random password will defeat the recovery step even though the handshake was captured successfully. A weak password will fall quickly. This is why WPA2 security is often described as only as strong as its pre-shared key.

For WPA3-SAE, the handshake still exists but the offline test does not apply, because the SAE exchange does not provide a verifier for a guessed password, as described in [[SAE]] and [[WPA3-Limitations]]. An auditor must not apply a WPA2 workflow to a WPA3 capture and claim a result.

Detection of handshake capture is practically impossible because the capture is passive. The active steps that often accompany an attack, such as deauthentication, can be detected, as described in [[Deauthentication-Linux]]. The best defense is prevention: a strong key, WPA3 where possible, and physical containment.

## 6. Advanced: PTK derivation details

The PTK is derived with a pseudorandom function from the PMK and a concatenation of fixed labels, the two nonces, and the two MAC addresses. The exact construction is specified in IEEE 802.11i. The resulting key material is split into the KCK, the KEK, the temporal encryption key, and integrity keys. Because the nonces and addresses are unique to a session, the derived keys are unique even when the PMK is the same.

This explains why the same password produces different keys on each connection. An attacker cannot precompute a table of keys for a password and reuse it across sessions, because the nonces change every time. It also explains why a recorded handshake cannot be replayed to join the network: the attacker would need to know the PMK and produce the correct integrity check for the new nonces.

Replay counters protect the handshake itself. Each EAPOL frame carries a replay counter, and a receiver ignores frames with an older value. This prevents an attacker from replaying an earlier handshake message to disrupt key installation. In a capture you can see the counter increasing across the four frames. A repeated or decreasing counter is a sign of a crafted frame, which is a detection clue developed in [[Capture-Analysis]].

For automation, a script can parse the four EAPOL frames and extract the nonces and addresses, then compute the PTK from a candidate password using a cryptographic library. This is essentially what an offline auditing tool does, and it is worth implementing once in a lab to understand the process. Educational reimplementations must be labelled as such and used only with dummy credentials. Use a maintained cryptographic library rather than writing primitives yourself.

## 7. Security properties in summary

The handshake is designed around three properties. First, mutual possession of the master key is proved through integrity checks that only someone who knows the PMK can produce. Second, fresh session keys are derived from random nonces so that each association is unique. Third, the group key is distributed securely to members of the network. These properties are what make a WPA2 network with a strong key difficult to attack directly, and they are why the practical attack moves to the password rather than the cryptography.

A subtle property is that the access point is not authenticated to the client in Personal mode. The handshake proves that both sides know the same pre-shared key, but anyone who knows that key can impersonate the access point. This is why a pre-shared key network is vulnerable to an evil twin run by someone who knows the password, as described in [[Evil-Twin-Linux]]. Enterprise mode fixes this by using a server certificate that the client validates, described in [[802.1X-Linux]].

Another property is that the handshake does not provide forward secrecy in the Personal mode. If an attacker captures the handshake and later learns the password, all traffic protected by that session can be decrypted, because the keys are derived from the password and the recorded nonces. This is a real limitation and another reason to choose a strong key and to rotate it if exposure is suspected. Enterprise modes with stronger key exchanges can offer better properties, depending on the method used.

For an auditor, summarising these properties in a report is more valuable than listing commands. A finding should state what the handshake proves, what it does not prove, and what an observer can derive from it. That explanation turns a captured file into evidence with a clear meaning, which is the standard expected in a professional report.

## 8. Worked lab scenario

Configure your lab access point with WPA2-Personal and a long dummy key. Associate a client and capture the exchange. Identify each of the four frames by its nonce and key information flags, and explain in your notes what each proves. Then disconnect and reconnect the client and capture a second handshake. Compare the nonces: they should differ even though the password is the same. This demonstrates that session keys are fresh. Next, run an offline wordlist test with a small list containing the correct dummy password and several wrong ones, and confirm that only the correct candidate passes the integrity check. Record the commands and the observed results without inventing output. Finally, change the access point to WPA3-SAE and repeat the capture, noting that the same offline test does not apply. All work must remain in your own isolated lab.

## 9. Common mistakes

A common mistake is claiming that a captured handshake contains the password. It does not; it contains a verifier that lets an offline tool test guesses.

Another mistake is treating fewer than four EAPOL frames as a complete handshake. Some tools need only a subset, but a teaching lab should require all four.

A third mistake is applying WPA2 analysis to WPA3. The handshake is still present, but the offline test does not apply to SAE.

## References

- IEEE Standard for Information Technology, "Part 11: Amendment 6: Medium Access Control (MAC) Security Enhancements," IEEE 802.11i-2004. https://standards.ieee.org/ieee/802.11/4062/. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airodump-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airodump-ng. Accessed 2026-11-25.
- Wireshark Documentation, "EAPOL" dissector reference — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/dfref/e/eapol.html. Accessed 2026-11-25.
- `tshark(1)` man page — Wireshark Foundation, 4.x. https://www.wireshark.org/docs/man-pages/tshark.html. Accessed 2026-11-25.
- Wi-Fi Alliance, "Wi-Fi Protected Access 2" — Wi-Fi Alliance, current. https://www.wi-fi.org/discover-wi-fi/wi-fi-certified-wpa2. Accessed 2026-11-25.
