---
title: SSID and BSSID
aliases:
  - Service Set Identifier
  - Basic Service Set Identifier
tags:
  - network-security
  - wireless
  - identifiers
  - 80211
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# SSID and BSSID

> [!info]+ Key idea
>
> The SSID is the human-readable name of a wireless network, while the BSSID is the unique identifier of one specific access point radio. Confusing the two leads to common mistakes: hiding an SSID is not security, and several APs with one SSID still have different BSSIDs.

---

## 1. SSID: the network name

The Service Set Identifier (SSID) is a label of 0 to 32 octets that names a wireless network. It is carried in the SSID information element, which has element ID 0 and a length field giving the number of octets in the name. The human-readable form is what you see when you look at available networks, for example `Lab-AP`.

In an infrastructure network, the same SSID is normally configured on every AP that belongs to the same Extended Service Set (ESS). This lets users see one network name while roaming between APs. In an ad-hoc network (IBSS), the SSID identifies the ad-hoc group.

The SSID appears in several frame types:

- Beacon frames: the AP includes the SSID in the SSID element so clients can discover the network. An AP with a hidden SSID sends a beacon with a zero-length SSID element.
- Probe Request frames: a client looking for a specific network includes that SSID in its probe request.
- Probe Response frames: an AP replies with the SSID.
- Association Request and Reassociation Request frames: the client states which SSID it wants to join.

> [!warning]+ A hidden SSID provides no meaningful security
>
> When an AP hides its SSID, the name disappears from beacons but still appears in probe requests, probe responses, and association frames. A passive listener can recover it in seconds. Worse, clients actively probe for the hidden SSID wherever they go, advertising it and undermining user privacy. Do not treat SSID hiding as a security control.

---

## 2. BSSID: the radio identifier

The Basic Service Set Identifier (BSSID) identifies one Basic Service Set, which in infrastructure mode corresponds to one AP radio. It is a 48-bit MAC address, normally the MAC address of the AP's wireless interface.

For example, an AP with radio MAC `00:11:22:33:44:01` uses that address as its BSSID. Clients associated with it are in the BSS identified by that BSSID. If a second AP uses SSID `Lab-AP` but radio MAC `00:11:22:33:44:02`, it is a different BSS with a different BSSID, even though users see the same name.

The BSSID matters for several reasons:

- Clients use it to distinguish APs when roaming. A client that sees two beacons with the same SSID uses the BSSID to tell them apart.
- It appears in the MAC header of 802.11 frames. In a frame from a client to the AP, the BSSID is in the Address 1 field. In a frame from the AP, the BSSID is in the Address 2 (transmitter) field.
- It is used in key derivation. The authenticator MAC address, which equals the BSSID, is one input to the Pairwise Transient Key (PTK) in the 4-Way Handshake. See [[WPA2-Personal]].
- WIDS systems compare observed BSSIDs against an authorised list to detect rogue APs.

A special value, the wildcard BSSID (`FF:FF:FF:FF:FF:FF`), is used in some management frames, such as probe requests from a client that is not yet associated. In an IBSS (ad-hoc) network, the BSSID is a randomly generated 48-bit MAC address with the locally administered bit set, because there is no AP to supply one.

---

## 3. SSID versus BSSID versus ESSID

The terms are often used loosely, so the distinctions are worth stating precisely.

| Term | What it identifies | Scope | Typical form |
|---|---|---|---|
| SSID | Network name advertised to users | One ESS or one IBSS | Text, 0-32 octets, e.g. `Lab-AP` |
| BSSID | One AP radio or one ad-hoc group | One BSS | 48-bit MAC address |
| ESSID | Name of an Extended Service Set | Same value as the SSID in an ESS | Text, identical to SSID |

In practice, ESSID and SSID are used interchangeably. The formal distinction is that an ESS is a set of BSSs connected by a distribution system, and the ESSID is the shared name of that set.

---

## 4. Information element structure

The SSID information element uses the standard Type-Length-Value layout shared by all 802.11 information elements.

| Field | Size | Meaning |
|---|---|---|
| Element ID | 1 octet | 0 for SSID |
| Length | 1 octet | Number of SSID octets, 0-32 |
| SSID | 0-32 octets | The network name in UTF-8 form |

A hidden SSID is represented by Length = 0 and no SSID octets. Note that length 0 does not mean "no network"; it means the name is omitted from this particular frame.

The BSSID is not an information element. It is a field in the MAC header, which is why it is always present and visible even when the SSID is hidden.

---

## 5. Multiple SSIDs on one AP

Most APs can broadcast several SSIDs from the same radio. Each SSID is a separate logical network, normally mapped to a VLAN. A typical lab configuration might be:

- `Lab-Corp`: WPA3-Enterprise, VLAN 10.
- `Lab-Guest`: OWE or WPA2-Personal, VLAN 20, client isolation.
- `Lab-IoT`: WPA2-Personal, VLAN 30, restricted firewall.

Each SSID has its own security settings and its own BSSID in many implementations, even though they share one physical radio. This is important for WIDS: seeing three BSSIDs from one AP is normal, and the authorised-BSSID list must include all of them.

Because all SSIDs share airtime, adding many of them wastes capacity: each one needs its own beacons. More importantly, every SSID is another configuration surface. An old guest SSID with WPS enabled can undermine an otherwise strong corporate SSID if both lead to the same management interface or VLAN.

---

## 6. Observing SSIDs and BSSIDs in a lab

These commands act on your own radio and AP.

```bash
# Purpose: scan and print BSSIDs with their SSIDs and frequencies (passive, no association)
iw dev wlan0 scan | grep -E '^BSS |SSID:|freq:'

# Purpose: show the BSSID your client is currently associated with
iw dev wlan0 link

# Purpose: show the AP's own BSSID as seen in the neighbour table
ip neigh show dev wlan0
```

Example output (illustrative) from a lab scan:

```text
BSS 00:11:22:33:44:01(on wlan0)
        freq: 2437
        SSID: Lab-AP
BSS 00:11:22:33:44:02(on wlan0)
        freq: 2437
        SSID: Lab-AP
```

This illustrates two APs sharing SSID `Lab-AP` with different BSSIDs, which is an ESS. The frequency 2437 MHz corresponds to channel 6 in the 2.4 GHz band. Do not use this information about any other network you observe.

In Wireshark, useful display filters for these fields are:

```text
wlan.fc.type_subtype==0x08          # beacon frames
wlan.bssid == 00:11:22:33:44:01     # frames for one BSS
wlan.ssid == "Lab-AP"               # frames carrying a specific SSID
```

`wlan.fc.type_subtype==0x08` selects beacons, `wlan.bssid` filters by the BSSID field, and `wlan.ssid` matches the SSID information element. Open only a capture you made of your own AP or a prepared capture.

---

## 7. Security implications

- SSID is not a secret. Never use it as a credential or as the sole basis for trusting a network.
- SSID alone is not a secure network identifier. An evil twin can copy both SSID and BSSID. Mutual authentication through 802.1X with server certificates is what proves the network's identity.
- BSSID is used in key derivation, so a change of AP radio changes the PTK. This is why roaming requires key material to be cached or re-derived.
- Client probe requests leak remembered SSIDs. Modern operating systems use randomised MAC addresses to reduce tracking, but disabling auto-connect and removing stale networks is still good hygiene.
- Hidden SSIDs cause clients to probe more aggressively, which is worse for privacy than broadcasting the name.

---

## 8. Summary

The SSID names a network; the BSSID identifies one radio within it. The SSID is a 0-32 octet information element visible in beacons, probes, and associations; the BSSID is a 48-bit MAC address in the frame header. Hiding the SSID is not a security control. Multiple SSIDs per AP create separate logical networks that must each be configured securely, and all of their BSSIDs should be tracked by a WIDS.

---

## References

- [IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2021. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines to Protect Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2014. Accessed 2026-11-23.
- [Wireshark display filter reference: IEEE 802.11](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [Linux kernel documentation: iw](https://git.kernel.org/pub/scm/linux/kernel/git/jberg/iw.git) — Linux Kernel, current. Accessed 2026-11-23.
