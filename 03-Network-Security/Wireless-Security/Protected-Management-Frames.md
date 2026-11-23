---
title: Protected Management Frames
aliases:
  - IEEE 802.11w
  - Management Frame Protection
  - PMF and MFPR MFPC
tags:
  - wireless-security
  - protocol
  - 80211w
  - management-frames
  - defense
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Protected Management Frames

> [!info]+ Key idea
>
> Protected Management Frames (PMF, the IEEE 802.11w amendment) add integrity and replay protection to selected management frames. Without PMF, anyone can forge a deauthentication frame and disconnect a client; with PMF required, that frame is rejected because it cannot carry a valid integrity check.

> [!note]+ Where this note fits
>
> [[Wireless-Management-Frames]] defines the frame types and information elements, [[Management-Frame-Attacks]] and [[Deauthentication-Attacks]] explain the abuse, and [[WPA3-Deployment]] covers migration. This note explains the 802.11w mechanism itself and how to verify it on your own AP.

## Why management frames need protection

IEEE 802.11 management frames such as beacons, probe responses, authentication, association, deauthentication, and disassociation were originally sent in the clear. Encryption protected data frames only. That design left a critical gap: a device that cannot encrypt a deauthentication frame can still forge one using the AP's BSSID (the AP's MAC address), and the receiving client has no way to tell it is fake.

IEEE 802.11w-2009, incorporated into later revisions of IEEE 802.11, closed part of that gap. It defines protection for "robust" management frames: principally deauthentication, disassociation, and many action frames. Beacons and probe responses remain unprotected, so PMF does not stop an attacker from advertising a fake network; that requires client-side controls such as server certificate validation in [[EAP]].

> [!important+] PMF is integrity, not confidentiality
>
> A protected management frame carries a MIC (message integrity code, a keyed hash) and a replay counter. It is not encrypted for secrecy in the way data frames are. The point is that a receiver can prove the frame came from a peer that holds the key and was not replayed.

## RSN capability advertisement

An AP advertises PMF support in the RSN information element (RSNE) carried in beacons and probe responses. Two bits in the RSN Capabilities field matter:

| Bit name | Meaning when set | hostapd equivalent |
|---|---|---|
| MFPC (Management Frame Protection Capable) | The device can use PMF | `ieee80211w=1` or `2` |
| MFPR (Management Frame Protection Required) | The device insists on PMF; association without it is refused | `ieee80211w=2` |

The exact bit positions are specified in IEEE 802.11-2020; tools such as Wireshark decode them by name, so verify against the standard and your tool version rather than assuming a position when writing a parser. The combination of the two bits gives three practical modes:

| Mode | MFPC | MFPR | Behaviour |
|---|---|---|---|
| Disabled | 0 | 0 | No PMF; all management frames accepted |
| Optional / capable | 1 | 0 | PMF used with clients that support it; legacy clients still allowed |
| Required | 1 | 1 | PMF mandatory; clients without it cannot associate |

WPA3 requires PMF, so a WPA3 network uses the required mode ([[WPA3]], [[WPA3-Personal]]). WPA2 networks may use any of the three, which is why migration is a staged decision ([[WPA3-Deployment]]).

## How protection works

PMF uses two different integrity mechanisms depending on whether the frame is unicast or broadcast/multicast:

- Unicast management frames are protected with the same pairwise cipher used for data, normally CCMP or GCMP. A key derived from the Pairwise Transient Key (PTK) computes the MIC, and the frame carries a packet number for replay protection.
- Broadcast and multicast management frames use BIP (Broadcast/Multicast Integrity Protocol) with an IGTK (Integrity Group Temporal Key). The MIC is carried in a Management MIC Information Element (MMIE) appended to the frame.

```mermaid
sequenceDiagram
    participant A as Legitimate AP
    participant C as Client
    participant X as Attacker on lab channel
    Note over A,C: Association with PMF required negotiated
    X-->>C: Forged Deauthentication claiming AP BSSID
    C->>C: No valid MIC or key ID, frame discarded
    Note over X,C: Client stays connected
    A->>C: Deauthentication with valid MIC and sequence number
    C->>C: MIC verified and replay counter accepted
    Note over A,C: Legitimate disconnect processed
```

Reading the diagram: the forged frame has the right addresses and subtype but no valid MIC, so the client discards it. The legitimate frame carries a MIC computed with the shared key and a fresh sequence number. The attacker cannot produce it without the key. This is the direct defence against the technique described in [[Deauthentication-Attacks]].

PMF requires a strong cipher. TKIP cannot provide the required protection, so a network using TKIP cannot use PMF; remove TKIP before enabling it ([[WPA2]]).

## Attack surface and limitations

| Threat | Without PMF | With PMF required |
|---|---|---|
| Forged deauthentication to a client | Effective | Rejected by client |
| Forged disassociation | Effective | Rejected |
| Forged action frames | Effective | Many rejected |
| Fake beacon or probe response | Effective | Still possible; PMF does not protect beacons |
| Evil twin with same SSID | Effective | Still possible; use EAP server validation |
| Downgrade to optional PMF | Possible | Not possible when required |

PMF is therefore one layer, not a complete answer to [[Management-Frame-Attacks]]. An attacker can still jam the band, advertise a competing SSID, or exploit a client that does not validate certificates. WIDS detection ([[Wireless-Intrusion-Detection]]) remains useful because an attacker can still send the forged frames even if clients ignore them; the attempt itself is evidence.

## Capability versus required: migration trade-offs

Setting PMF to required immediately is the strongest choice but breaks clients that lack support. Many older IoT devices, printers, and embedded clients fall into this category. A safe rollout:

1. Inventory client types and note which ones lack PMF. Use [[Wireless-Monitoring]] and controller client details.
2. Set `ieee80211w=1` (optional) and confirm that capable clients actually negotiate PMF. A configuration that merely advertises capability is not proof.
3. Fix or replace non-PMF clients. Check firmware updates first.
4. Move to `ieee80211w=2` (required) in a maintenance window, then verify association and that forged frames are ignored.
5. Keep a rollback configuration, because a missed client type can cause a widespread outage.

If the network is WPA3, step 2 is not available: WPA3 mandates PMF required. Plan client replacement before enabling WPA3 ([[WPA3-Deployment]]).

## Practical configuration and verification

Assume Ubuntu 24.04, `hostapd` 2.11, and your own lab AP on `192.168.56.0/24`.

Before (legacy WPA2, no PMF):

```ini
# /etc/hostapd/hostapd.conf - before
interface=wlan0
ssid=Lab-Legacy
wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
wpa_passphrase=Lab-Only-Password-123
```

After (WPA2 with PMF required):

```ini
# /etc/hostapd/hostapd.conf - after
interface=wlan0
ssid=Lab-Secure
wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
wpa_passphrase=Lab-Only-Password-123
ieee80211w=2
```

`ieee80211w=2` makes MFPR and MFPC set. Use `1` for the optional migration stage. Do not set PMF required while TKIP is still in `rsn_pairwise`.

> [!warning]+ Access-affecting change
>
> Setting `ieee80211w=2` disconnects clients that do not support PMF, and changing the SSID creates a new network. Make the change on a lab SSID first, keep the previous config as `/etc/hostapd/hostapd.conf.good`, and roll back with `sudo systemctl stop hostapd`, `sudo cp /etc/hostapd/hostapd.conf.good /etc/hostapd/hostapd.conf`, and `sudo systemctl start hostapd`.

Start with debug output and check a lab client's association:

```bash
sudo hostapd /etc/hostapd/hostapd.conf -d
```

Illustrative output:

```text
# Example output (illustrative), hostapd 2.11
wlan0: STA aa:bb:cc:dd:ee:03 IEEE 802.11: associated
wlan0: STA aa:bb:cc:dd:ee:03 WPA: KEY_COMPLETED
wlan0: IEEE 802.11w: management frame protection enabled
```

On the client, confirm the negotiated setting:

```bash
wpa_cli -i wlan0 status
```

Illustrative output:

```text
# Example output (illustrative), wpa_cli 2.11
bssid=aa:bb:cc:dd:ee:01
ssid=Lab-Secure
wpa_state=COMPLETED
key_mgmt=WPA-PSK
ieee80211w=2
```

A client block for PMF required:

```ini
network={
    ssid="Lab-Secure"
    key_mgmt=WPA-PSK
    psk="Lab-Only-Password-123"
    ieee80211w=2
    pairwise=CCMP
}
```

Use `ieee80211w=1` during the optional stage. [[wpa_supplicant]] explains the rest of the block.

Packet-level verification with a capture of your own AP ([[Wireshark-for-Wireless]]):

```text
# Wireshark display filters
wlan.fc.type_subtype == 0x0c          # deauthentication frames
wlan.fc.type == 0                     # all management frames
wlan.rsn.capabilities.mfpc            # beacons advertising MFPC
wlan.rsn.capabilities.mfpr            # beacons advertising MFPR
```

Field names can differ between Wireshark versions; confirm in the display-filter reference. To test client behaviour, generate a forged deauthentication frame only against your own lab client with a tool you control, then observe in the client log and capture that the frame is ignored. Do not perform this test against any network or device you do not own.

Common errors: clients fail to associate after `ieee80211w=2` (they lack PMF), `hostapd` reports that the driver does not support management frame protection (update driver or firmware), and beacons still show MFPC unset (the config was not reloaded; check `hostapd_cli -i wlan0 get_config`).

## Which frames are protected, and which are not

A common misconception is that PMF encrypts every management frame. It does not. The distinction matters when you assess what an attacker can still do:

| Frame or exchange | Protected by 802.11w | Consequence |
|---|---|---|
| Deauthentication | Yes | Forged teardown from a non-key-holder is rejected |
| Disassociation | Yes | Forged disconnect is rejected |
| Association request and response | No | Used to establish security state, so they are not PMF-protected |
| Beacon and probe response | No | A rogue AP can still advertise a network |
| Action frames | Many, with exceptions | Robust action frames carry a MIC; check the standard for exceptions |
| Data frames | Not by 802.11w | Protected separately by CCMP or GCMP from the four-way handshake |

This is why [[Rogue-AP-Detection]] and server certificate validation in [[EAP]] remain necessary even on a network with PMF required. PMF solves forgery of teardown frames between a client and an AP that already share keys; it does not prove that the AP is the one you intended to join.

## Group keys and rekeying

For broadcast and multicast management frames the AP uses an IGTK (Integrity Group Temporal Key) and BIP. The AP distributes the IGTK to associated clients during the group key handshake, which follows the four-way handshake. When `wpa_group_rekey` is configured on the AP, both the group data key and the IGTK are refreshed on schedule. A shorter interval limits the amount of traffic protected by one key but increases handshake overhead; a value such as 600 seconds is common in labs, while busy enterprise WLANs tune this against client count and roam rate.

Rekeying is also where interoperability problems appear. Some older clients fail to process a group key update correctly and silently stop receiving multicast traffic. If clients lose connectivity some minutes after associating rather than at association time, inspect group rekey behaviour before suspecting authentication.

## Interaction with roaming and WPA3

During a fast BSS transition ([[Secure-Roaming]]), the client and target AP derive fresh keys within the mobility domain. PMF protects the reassociation-related management frames when both sides have negotiated it. A mobility domain that mixes PMF-capable and non-PMF APs can produce inconsistent behaviour: a client may roam successfully to one AP and fail at another. Keep the PMF setting uniform across all APs in a mobility domain.

WPA3 makes PMF required, not optional. If you plan to enable 802.11r and WPA3 together, configure PMF required on every AP first, verify all clients associate, and only then enable FT. Doing it in the reverse order makes failures harder to attribute. [[WPA3-Deployment]] describes the migration sequence and PMF sits inside it as one control among several.

## Level 5: enterprise operation

At scale, PMF deployment is tracked as a migration metric: percentage of associations using PMF, count of legacy clients by type, and number of rejected associations due to MFPR. Controllers can export these as telemetry for [[Wireless-Monitoring]]. WIDS rules can alert on deauthentication floods even when PMF is required, because the attempt itself indicates an active attacker ([[Wireless-Intrusion-Detection]]). Audit checks should confirm both that PMF is required in policy and that beacons actually advertise MFPR, because configuration drift can silently weaken a WLAN ([[Wireless-Security-Auditing]]).

## Summary

PMF (IEEE 802.11w) authenticates deauthentication, disassociation, and many action frames using a MIC and replay protection, with unicast frames protected by CCMP or GCMP and multicast frames by BIP with an IGTK. RSN capabilities advertise MFPC (capable) and MFPR (required); hostapd maps these to `ieee80211w=1` and `2`. Required PMF blocks legacy clients, so migrate in stages and keep a rollback. PMF does not protect beacons or replace certificate validation, but it directly defeats forged deauthentication against clients that enforce it.

## References

- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current (802.11-2020, incorporating 802.11w). Accessed 2026-11-24.
- [IEEE 802.11w-2009 amendment](https://standards.ieee.org/ieee/802.11w/4144/) — IEEE, 2009. Accessed 2026-11-24.
- [Wi-Fi Alliance: WPA3](https://www.wi-fi.org/discover-wpa/wpa3) — Wi-Fi Alliance, current. Accessed 2026-11-24.
- [hostapd.conf example configuration file](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostapd / Jouni Malinen, current. Accessed 2026-11-24.
- [wpa_supplicant.conf example configuration file](https://w1.fi/cgit/hostap/plain/wpa_supplicant/wpa_supplicant.conf) — wpa_supplicant / Jouni Malinen, current. Accessed 2026-11-24.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-24.
