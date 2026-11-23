---
title: Wireless Association
aliases:
  - 802.11 Association
  - STA Association
tags:
  - network-security
  - wireless
  - 80211
  - protocol
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Association

> [!info]+ Key idea
>
> Association is the step where a client registers with a specific access point and the AP creates state for it. It happens after 802.11 authentication and, in a secured network, before the key handshake. Association is not authentication: it establishes a link, not proof of identity.

---

## 1. Where association fits

The 802.11 state machine has three states, described in [[IEEE-802.11-Architecture]]. A client begins unauthenticated and unassociated. It first performs 802.11 authentication (usually Open System), which moves it to authenticated but unassociated. It then sends an Association Request. If the AP replies with a successful Association Response, the client enters the associated state.

Only then does the real security work begin. On a WPA2-Personal network the 4-Way Handshake runs; on WPA3-Personal SAE runs before the 4-Way Handshake; on an enterprise network 802.1X/EAP runs followed by the 4-Way Handshake. Until those complete, the AP does not allow the client to send data frames to the network.

> [!note]+ Association versus authentication
>
> Association answers "which AP am I attached to?" Authentication answers "who is allowed in?" An open network skips real authentication entirely, which is why a client can be associated yet have no meaningful security.

---

## 2. The association exchange

The exchange consists of two management frames:

1. The client sends an Association Request frame to the AP.
2. The AP replies with an Association Response frame containing a status code and an Association ID (AID).

Both are management frames, subtype 0 and subtype 1 respectively, and are normally unauthenticated. PMF (802.11w) can protect reassociation frames but not the initial association request in the same way, because there is no key yet.

```mermaid
sequenceDiagram
    participant STA as Client STA
    participant AP as Access Point
    STA->>AP: Authentication Request (Open System)
    AP-->>STA: Authentication Response (status 0 = success)
    Note over STA,AP: State 2: authenticated, unassociated
    STA->>AP: Association Request (SSID, rates, RSN IE, listen interval)
    AP-->>STA: Association Response (status 0, AID)
    Note over STA,AP: State 3: associated
    AP->>STA: EAPOL-Key message 1 (ANonce) or SAE Commit
    Note over STA,AP: Security handshake establishes keys
```

The diagram shows that association is only a link-layer registration. The security handshake follows it. The AID is a 16-bit identifier the AP assigns to the client for power management and frame delivery.

---

## 3. Association Request fields

The Association Request frame body contains fixed fields and information elements.

| Field or element | Size | Purpose |
|---|---|---|
| Capability Information | 2 octets | Declares client capabilities such as ESS, IBSS, privacy, and QoS |
| Listen Interval | 2 octets | How often the client wakes to receive buffered frames, in beacon intervals |
| SSID element | Variable | The network the client wants to join |
| Supported Rates element | Variable | Data rates the client supports |
| Extended Supported Rates element | Variable | Additional rates if more than eight |
| RSN element (ID 48) | Variable | AKM suite, pairwise cipher, group cipher, and RSN capabilities |
| QoS Capability element | Variable | Present if the client supports QoS |
| Power Capability element | Variable | Present in some bands |

The Capability Information field is shared with beacon frames; its bit layout is described in [[Wireless-Management-Frames]]. The Privacy bit indicates that the client expects encryption. The RSN element is the important security field: it tells the AP which AKM and cipher the client can use. A mismatch here results in a failed association or a failed handshake.

The Listen Interval matters for power saving and indirectly for security. A long listen interval means the AP buffers frames longer. An attacker who can send forged management frames may exploit power-saving state; PMF mitigates this.

---

## 4. Association Response fields

| Field or element | Size | Purpose |
|---|---|---|
| Capability Information | 2 octets | The AP's capabilities |
| Status Code | 2 octets | 0 means success; non-zero values are defined failure reasons |
| Association ID (AID) | 2 octets | Identifier assigned to the client, valid only on success |
| Supported Rates element | Variable | Rates the AP supports |
| Extended Supported Rates element | Variable | Additional rates |
| RSN element | Variable | Confirms the security suite that will be used |

Status code 0 means success. Common non-zero status codes include 1 (unspecified failure), 17 (AP unable to handle the request), 18 (association denied because the client does not have the required authentication or security capabilities), and 34 (association denied because the AP could not support all the requested rates). These codes appear in Wireshark and `hostapd` debug output and are useful for troubleshooting.

The AP may also include the RSN element in the response to confirm the negotiated suite. If the client requested WPA3 SAE and the AP responds with only PSK, the client should reject the network rather than downgrade.

---

## 5. Reassociation

When a client moves from one AP to another within the same ESS, it uses Reassociation Request and Reassociation Response frames instead of Association frames. The Reassociation Request includes the BSSID of the current AP, so the new AP can contact the old one through the distribution system to retrieve buffered frames and, if supported, cached keying material.

Fast roaming mechanisms such as 802.11r (FT, Fast BSS Transition) allow the client to derive new keys with the target AP before leaving the current one. PMK caching (802.11i) lets a client reuse a cached PMK with an AP it has previously authenticated with. Both reduce the delay caused by a full 802.1X exchange. See [[Secure-Roaming]].

From a security view, reassociation is risky: an attacker can forge a reassociation request to move a client to a rogue AP. PMF protects reassociation frames, which is one of its main benefits.

---

## 6. Failure scenarios and attacks

- Association flooding: an attacker sends many association requests with random MAC addresses, exhausting the AP's client table. Defences include AP resource limits and WIDS detection.
- Deauthentication and disassociation: forged management frames disconnect clients. PMF is the defence.
- Downgrade at association: an evil twin advertises weaker security, and a permissive client accepts it. Strict client configuration and PMF help.
- AID exhaustion: a small number of AIDs are available, so resource exhaustion is possible.

Every attack here is addressed in the attack module of the learning plan; the defensive principle is always the same: protect management frames where possible, monitor the spectrum, and configure clients strictly.

---

## 7. Observing association in a lab

```bash
# Start your own AP with debug output; hostapd prints association events
sudo hostapd /etc/hostapd/hostapd.conf

# On the AP, list associated stations and their AIDs
sudo hostapd_cli all_sta

# On the client, confirm the associated state and negotiated suite
wpa_cli -i wlan0 status

# Show link details including the AP's BSSID
iw dev wlan0 link
```

`hostapd_cli all_sta` lists each station with its capabilities and statistics. `wpa_cli status` shows `wpa_state=COMPLETED` after a successful association and handshake. If the state is `ASSOCIATING` or `ASSOCIATED` and never reaches `COMPLETED`, the security handshake is failing, not the association itself.

Wireshark filters on a capture of your own AP:

```text
wlan.fc.type_subtype==0x00    # Association Request
wlan.fc.type_subtype==0x01    # Association Response
wlan.fc.type_subtype==0x02    # Reassociation Request
wlan.fc.type_subtype==0x03    # Reassociation Response
wlan.fc.type_subtype==0x0a    # Disassociation
wlan.fc.type==0               # all management frames
```

Expanding an Association Request in Wireshark shows the Capability Information, SSID, Supported Rates, and RSN information elements discussed above. Compare them with the AP's beacon to see how negotiation works.

---

## 8. Summary

Association registers a client with an AP and assigns an AID. It follows 802.11 authentication and precedes the real security handshake. The Association Request carries capabilities, SSID, rates, and the RSN element; the Response carries a status code, AID, and the confirmed suite. Reassociation supports roaming. Because these frames are unprotected without PMF, they are a target for attacks, and successful association must never be confused with successful authentication.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [hostapd: IEEE 802.11 AP and IEEE 802.1X/WPA/WPA2/EAP authenticator](https://w1.fi/hostapd/) — Jouni Malinen and contributors, current. Accessed 2026-11-23.
- [Wireshark display filter reference: IEEE 802.11](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [RFC 5247: EAP Key Management Framework](https://www.rfc-editor.org/rfc/rfc5247) — B. Aboba, D. Simon, P. Eronen, IETF, August 2008. Accessed 2026-11-23.
