---
title: WPA2
aliases:
  - Wi-Fi Protected Access II
  - Robust Security Network
tags:
  - network-security
  - wireless
  - cryptography
  - rsn
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# WPA2

> [!info]+ Key idea
>
> WPA2 is the Wi-Fi Alliance's implementation of the completed IEEE 802.11i security amendment. It replaces TKIP with AES-CCMP, introduces the Robust Security Network, and uses the 4-Way Handshake to derive fresh keys. WPA2 remains widely deployed and is secure when configured with AES and PMF.

---

## 1. Origins and status

IEEE 802.11i was ratified in June 2004. It replaced the short security clause of the original 802.11 standard with a full security architecture. The Wi-Fi Alliance published an interoperable profile of that architecture under the name WPA2, also called RSN (Robust Security Network).

The central changes from WPA were:

- AES-CCMP replaced RC4-based TKIP as the mandatory cipher.
- The RSN information element (ID 48) replaced the vendor-specific WPA element.
- Formal key hierarchies and the 4-Way Handshake were defined.
- A group key handshake allowed the multicast key to be refreshed.

WPA2 was later incorporated into IEEE 802.11-2007 and all subsequent revisions. It remains a solid choice when WPA3 is unavailable, provided PMF is enabled and TKIP is disabled.

---

## 2. The Robust Security Network

An RSN is a network that only permits RSN associations, which are associations whose security is established with the 4-Way Handshake. The RSN architecture defines two key hierarchies:

- Pairwise key hierarchy: protects unicast traffic between one client and one AP.
- Group key hierarchy: protects multicast and broadcast traffic from the AP to all clients.

RSN also defines two access control models:

- RSNA with PSK (WPA2-Personal): the AP and client share a passphrase.
- RSNA with 802.1X (WPA2-Enterprise): authentication is delegated to a RADIUS server.

Both models end with the same 4-Way Handshake. The difference is where the PMK comes from.

---

## 3. AES-CCMP: the cipher

CCMP stands for Counter Mode with Cipher Block Chaining Message Authentication Code Protocol. It uses the AES block cipher in CCM mode, which combines two cryptographic constructions:

- Counter (CTR) mode for confidentiality. AES generates a keystream by encrypting a set of counters, and the keystream is XORed with the plaintext.
- CBC-MAC for integrity. A chained series of AES operations produces a message authentication code over the data and selected header fields.

This is an authenticated encryption mode: it provides confidentiality and integrity in one construction, which is safer than bolting a MAC onto a stream cipher as WEP did.

### CCMP parameters

| Parameter | Value | Purpose |
|---|---|---|
| Cipher | AES-128 | Block cipher in CCM mode |
| Key | 128-bit TK | Temporal key for this session and direction |
| PN | 48-bit | Packet Number, used as a counter and replay protection |
| Nonce | 13 octets | PN (6) + A2 (6) + Priority (1) |
| MIC | 8 octets | Integrity value computed over AAD and payload |
| CCMP header | 8 octets | 6-octet PN plus a 2-octet Key ID/reserved field |

The nonce must never repeat with the same key. Because the PN increases for every frame and the transmitter address (A2) is included, two stations using the same TK cannot accidentally produce the same nonce. Reusing a nonce with CTR mode would expose the XOR of two plaintexts, exactly the failure that WEP's short IV caused.

### Additional Authentication Data

CCMP protects more than the frame body. It computes the MIC over:

- The MPDU data field.
- A portion of the 802.11 MAC header, assembled as Additional Authentication Data (AAD) from the Frame Control field, Addresses 1-3, Sequence Control, and, when present, Address 4 and QoS Control.

Certain header bits are masked when building the AAD, because they can legitimately change in transit. The effect is that an attacker cannot modify the source or destination addresses, the sequence number, or the QoS priority without invalidating the MIC. This is a major improvement over WEP, where the header was completely unprotected.

### Encryption process

1. Increment the PN for this frame.
2. Build the 13-octet nonce from the PN, transmitter address (A2), and priority.
3. Build the AAD from the MAC header fields.
4. Compute the CBC-MAC over the AAD and plaintext to produce an 8-octet MIC.
5. Use AES-CTR with the nonce to encrypt the plaintext and the MIC.
6. Prepend the 8-octet CCMP header containing the PN and Key ID, set the Protected Frame bit, and transmit.

```mermaid
flowchart LR
    P["Plaintext MPDU data"] --> CBC["AES-CBC-MAC with TK and nonce"]
    H["MAC header fields as AAD"] --> CBC
    CBC --> MIC["8-octet MIC"]
    P --> CTR["AES-CTR with TK and nonce"]
    MIC --> CTR
    CTR --> C["Encrypted data and MIC"]
    PN["48-bit PN"] --> HDR["8-octet CCMP header"]
    HDR --> F["Protected data frame"]
    C --> F
```

The diagram shows that the same nonce is used both for the integrity calculation and for encryption, which is how CCM binds the two together. The PN is sent in the clear in the CCMP header so the receiver can check for replay.

### Decryption and replay protection

The receiver checks that the PN is greater than the last PN accepted for that key and direction. If it is not, the frame is discarded as a replay. It then rebuilds the nonce and AAD, decrypts, recomputes the MIC, and compares. Any mismatch causes the frame to be dropped.

---

## 4. The key hierarchy

WPA2 derives keys in layers, each with a specific purpose.

| Key | Size | Source | Purpose |
|---|---|---|---|
| PMK (Pairwise Master Key) | 256 bits | PSK derivation or EAP MSK | Root key for pairwise session |
| PTK (Pairwise Transient Key) | 384 bits for CCMP | PRF over PMK, ANonce, SNonce, AA, SPA | Session key for one client-AP pair |
| KCK | 128 bits | First 128 bits of PTK | Computes MIC on EAPOL-Key frames |
| KEK | 128 bits | Next 128 bits of PTK | Encrypts the GTK in message 3 |
| TK | 128 bits | Final 128 bits of PTK | CCMP encryption of unicast frames |
| GMK (Group Master Key) | 256 bits | AP-internal random value | Root for group key |
| GTK (Group Temporal Key) | 128 bits | PRF over GMK, AA, GNonce | CCMP encryption of multicast/broadcast |
| GNonce | 256 bits | AP-internal random value | Freshness input for GTK |

The PMK is not used to encrypt data. It exists only to derive the PTK. The PTK is split into three parts, each with a single job. Separating the KCK, KEK, and TK prevents a weakness in one use from compromising the others.

The PTK derivation uses a pseudo-random function based on HMAC-SHA1:

```text
PTK = PRF-384(PMK, "Pairwise key expansion",
              min(AA,SPA) || max(AA,SPA) ||
              min(ANonce,SNonce) || max(ANonce,SNonce))
```

Sorting the addresses and nonces ensures both sides compute exactly the same input even though they generate different nonces. The GTK derivation is:

```text
GTK = PRF-128(GMK, "Group Key Expansion", AA || GNonce)
```

The GMK and GNonce never leave the AP; clients receive only the resulting GTK, encrypted with their own KEK.

---

## 5. The 4-Way Handshake in detail

The 4-Way Handshake is the core of WPA2. It proves that both sides know the PMK without revealing it, agrees on the security suite, and delivers the group key. It consists of four EAPOL-Key frames exchanged after association.

```mermaid
sequenceDiagram
    participant STA as Supplicant (client)
    participant AP as Authenticator (AP)
    Note over AP: has PMK, generates ANonce, has GMK/GNonce
    AP->>STA: Msg 1: EAPOL-Key, ANonce, Replay Counter=n, no MIC, Key ACK=1
    Note over STA: has PMK + SNonce + ANonce + MACs -> derives PTK (KCK, KEK, TK)
    STA->>AP: Msg 2: EAPOL-Key, SNonce, RSN IE, MIC(KCK), Replay Counter=n
    Note over AP: derives same PTK, verifies MIC with KCK, checks RSN IE
    AP->>STA: Msg 3: EAPOL-Key, Replay Counter=n+1, Install=1, Encrypted Key Data=1, GTK wrapped with KEK, RSN IE, MIC
    Note over STA: verifies MIC, decrypts GTK with KEK, installs TK and GTK
    STA->>AP: Msg 4: EAPOL-Key, Replay Counter=n+1, MIC, confirms installation
    Note over AP: verifies MIC, installs keys, controlled port authorized
```

### Step-by-step explanation

Message 1: The AP sends its ANonce (Authenticator Nonce), a fresh 256-bit random value, with a replay counter and no MIC. The Key ACK flag is set, meaning the AP expects a reply. At this point the client has everything it needs to compute the PTK: the PMK it already knows, the ANonce just received, its own freshly generated SNonce, and the two MAC addresses.

Message 2: The client sends its SNonce (Supplicant Nonce), its RSN information element, and a MIC computed with the KCK. It reuses the replay counter from message 1 so the AP can match the exchange. The AP derives the same PTK and verifies the MIC. A wrong passphrase produces a different PMK, a different PTK, and a MIC mismatch, which is exactly how an attacker can test password guesses offline.

Message 3: The AP sends the GTK encrypted (wrapped) with the KEK, its RSN element, and a MIC. The Install bit is set, telling the client to install the keys after verification. The Encrypted Key Data bit indicates that the Key Data field contains the wrapped GTK. The replay counter is incremented.

Message 4: The client sends a confirmation with a MIC and the same replay counter as message 3. The AP verifies it and then authorises the controlled port, allowing data frames to flow.

### EAPOL-Key frame fields

The handshake frames are EAPOL-Key frames, Ethertype `0x888E`, normally sent to the destination MAC `01:80:C2:00:00:03`.

| Field | Size | Purpose in the handshake |
|---|---|---|
| EAPOL Version | 1 octet | Usually 1 or 2 |
| EAPOL Type | 1 octet | 3 = EAPOL-Key |
| EAPOL Length | 2 octets | Length of the EAPOL-Key body |
| Descriptor Type | 1 octet | 1 = RC4/TKIP; 2 = AES/RSN (CCMP); 3 = GCMP |
| Key Information | 2 octets | Flags: version, pairwise/group, install, key ID, ACK, MIC, secure, encrypted key data |
| Key Length | 2 octets | Length of the temporal key, 16 for CCMP |
| Key Replay Counter | 8 octets | Matches the four messages and prevents replay |
| Key Nonce | 32 octets | Carries ANonce or SNonce |
| Key IV | 16 octets | Present with descriptor type 1 (TKIP); not used for CCMP |
| Key MIC | 16 octets | HMAC-SHA1-128 over the EAPOL-Key frame using the KCK |
| Key Data Length | 2 octets | Length of the Key Data field |
| Key Data | Variable | RSN element in messages 2 and 3; wrapped GTK in message 3 |

The Key Information field bit layout is:

| Bits | Meaning |
|---|---|
| 0-2 | Key Descriptor Version (1 = WPA/TKIP, 2 = RSN/CCMP, 3 = GCMP) |
| 3 | Key Type (0 = group key, 1 = pairwise key) |
| 4-5 | Reserved |
| 6 | Install flag |
| 7-8 | Key Index / Key ID |
| 9 | Key ACK |
| 10 | Key MIC present |
| 11 | Secure |
| 12 | Error |
| 13 | Request |
| 14 | Encrypted Key Data |
| 15 | Reserved |

Understanding this table lets you read a handshake in Wireshark: message 1 has ACK set and no MIC, message 2 has MIC set and carries the SNonce, message 3 has MIC, Install, and Encrypted Key Data set, and message 4 has only MIC set.

### Why the handshake is secure

- The PMK is never transmitted.
- Nonces make each PTK fresh, so captured handshakes cannot be replayed to derive old keys.
- The MIC proves possession of the PMK-derived KCK.
- The replay counter prevents message replay within a handshake.
- The GTK is encrypted with the KEK so only authenticated clients receive it.

> [!warning]+ KRACK
>
> In 2017, Mathy Vanhoef showed that flaws in implementations of the 4-Way Handshake and group key handshake could be abused by replaying certain message 3 variants, causing reinstallation of an already-used key. This is KRACK (Key Reinstallation Attack). The 802.11 standard was clarified and implementations were patched. The design ideas above remain sound; the problem was in state-machine handling. See [[KRACK-Fundamentals]].

---

## 6. Group key handshake

The GTK must be refreshed when a client leaves, so that a departing client cannot continue decrypting multicast traffic. IEEE 802.11i defines a two-message Group Key Handshake:

1. The AP sends a new GTK wrapped with each client's KEK, with a MIC.
2. Each client acknowledges with a MIC.

This handshake is separate from the 4-Way Handshake and uses the same EAPOL-Key frame format with the Key Type bit set to group. It was also affected by KRACK-style implementation issues.

---

## 7. RSN capabilities and PMF

The RSN element's capabilities field includes bits for Management Frame Protection Required and Management Frame Protection Capable. WPA2 originally did not require PMF, which left deauthentication attacks possible. IEEE 802.11w added PMF in 2009, and current guidance is to enable it for WPA2 as well as requiring it for WPA3. See [[Protected-Management-Frames]].

---

## 8. Security properties and limitations

WPA2 with AES-CCMP and PMF provides:

- Confidentiality through AES-CTR.
- Integrity through CBC-MAC, covering selected header fields.
- Replay protection through the 48-bit PN.
- Mutual proof of PMK possession through the 4-Way Handshake.
- Fresh session keys through nonces.

Limitations:

- WPA2-Personal with a weak passphrase is vulnerable to offline dictionary attacks against captured handshakes.
- WPA2 does not provide forward secrecy in personal mode: a stolen passphrase can decrypt previously captured traffic if the handshake was captured.
- Management frames are not protected unless PMF is enabled.
- KRACK showed that implementation state machines matter as much as the protocol design.
- TKIP in mixed mode reintroduces the older cipher's weaknesses.

Recommended configuration: WPA2-AES only, PMF enabled, WPS disabled, long random passphrase or EAP-TLS in enterprise, and all firmware current.

---

## 9. Observing a WPA2 handshake in a lab

```bash
# Start your lab AP with debug output
sudo hostapd /etc/hostapd/hostapd.conf

# Connect a lab client with debug output; wpa_supplicant prints handshake progress
sudo wpa_supplicant -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf -D nl80211 -d

# Capture EAPOL frames on your own lab interface (managed mode is sufficient for EAPOL)
sudo tcpdump -i wlan0 -s 0 -w /tmp/lab-eapol.pcap ether proto 0x888e
```

`tcpdump` with `ether proto 0x888e` captures EAPOL frames, including the four handshake messages, without needing monitor mode. On a Linux client, EAPOL frames are visible on the interface during association.

Wireshark filters:

```text
eapol                                  # all EAPOL frames
eapol.keydes.type == 2                 # AES/RSN EAPOL-Key descriptors
eapol.keydes.nonce                     # frames carrying a nonce
wlan.rsn.ie                            # beacons/associations with RSN element
wlan.fc.type_subtype==0x08             # beacons to inspect the RSN IE
```

Expand an EAPOL-Key frame in Wireshark to see the Key Information flags, replay counter, nonce, MIC, and Key Data length described in the table above. Confirm that message 3 carries the wrapped GTK. This is the most practical way to understand the handshake.

---

## 10. Summary

WPA2 implements IEEE 802.11i with AES-CCMP and the RSN architecture. CCMP uses AES in CCM mode with a 48-bit packet number, an 8-octet MIC, and protection of selected header fields. The 4-Way Handshake derives the PTK from the PMK and nonces, proves possession with MICs, and distributes the GTK encrypted with the KEK. Group rekeying uses a separate two-message handshake. WPA2 is secure when configured with AES only, PMF, and strong credentials, but personal mode lacks forward secrecy and weak passphrases remain vulnerable to offline guessing.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [IEEE Std 802.11i-2004: MAC Security Enhancements](https://standards.ieee.org/ieee/802.11i/3327/) — IEEE, July 2004. Accessed 2026-11-23.
- [RFC 5247: EAP Key Management Framework](https://www.rfc-editor.org/rfc/rfc5247) — B. Aboba, D. Simon, P. Eronen, IETF, August 2008. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
- [KRACK attacks: Key Reinstallation Attacks](https://www.krackattacks.com/) — M. Vanhoef, 2017. Accessed 2026-11-23.
- [hostapd.conf configuration file documentation](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostap project, current. Accessed 2026-11-23.
