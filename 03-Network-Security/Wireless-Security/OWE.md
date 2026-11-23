---
title: OWE
aliases:
  - Opportunistic Wireless Encryption
  - Wi-Fi Enhanced Open
  - Unauthenticated Encryption for Wi-Fi
tags:
  - wireless-security
  - protocol
  - owe
  - privacy
  - open-networks
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# OWE

> [!info]+ Key idea
>
> Opportunistic Wireless Encryption (OWE) encrypts the wireless link of an open network without asking for a password. The client and AP perform a Diffie-Hellman exchange during association, derive a PMK, and then run the normal four-way handshake. It stops passive eavesdropping but does not authenticate the network, so an active impostor remains possible.

> [!warning]+ Citation correction
>
> The assignment that requested this note named RFC 8134 as the OWE specification. That is incorrect: RFC 8134 is the "Management Incident Lightweight Exchange (MILE) Implementation Report". OWE is specified in RFC 8110, "Opportunistic Wireless Encryption", published March 2017 and updated by RFC 9672. This note cites RFC 8110 and flags the discrepancy rather than repeating the error.

> [!note]+ Where this note fits
>
> [[WPA3-Personal]] authenticates with a password using SAE, [[WPA3-Deployment]] covers deployment, and [[Protected-Management-Frames]] explains PMF. OWE is the "Enhanced Open" alternative used when there is no password at all.

## The problem OWE solves

RFC 8110 describes a common deployment pattern: a café, airport, or hotel offers free internet over an open (unencrypted) network because distributing credentials is impractical. Passive observers can read everything on the air. Many operators try to fix this with a public pre-shared key printed on a menu or wall, but that does not help: because everyone knows the PSK, a passive attacker can capture the four-way handshake and derive the traffic keys, and an attacker who arrives late can send a forged deauthentication frame to force a new handshake ([[Deauthentication-Attacks]], [[Wireless-Eavesdropping]]).

OWE replaces the shared secret with an ephemeral Diffie-Hellman exchange. Each client and the AP create fresh keying material for that session. A passive observer cannot derive the keys, and there is no password to distribute. RFC 8110 explicitly frames this as opportunistic security: encryption is provided most of the time, but authentication is not.

Wi-Fi Alliance certifies this capability as "Wi-Fi Enhanced Open". The certification and the RFC describe the same mechanism, but the certification adds interoperability requirements and a transition mode for mixed deployments.

## Discovery and packet structures

An OWE-capable AP advertises support by adding an Authentication and Key Management (AKM) suite selector to the RSN information element in beacons and probe responses. The selector is OUI `00-0F-AC` with suite type 18, meaning "Opportunistic Wireless Encryption". [[Wireless-Management-Frames]] explains where information elements sit in a management frame.

During association, OWE adds a Diffie-Hellman Parameter element to the association request and response:

| Field | Size | Meaning |
|---|---|---|
| Element ID | 1 octet | 255, indicating an extended element ID |
| Length | 1 octet | Length of the value field |
| Element ID Extension | 1 octet | 32, identifying the Diffie-Hellman Parameter element |
| Group | 2 octets | Domain parameter set identifier in little-endian order |
| Public key | Variable | The sender's Diffie-Hellman public key |

RFC 8110 requires compliant implementations to support group 19, a 256-bit elliptic curve group. If the AP does not support the group proposed by the client, it replies with status code 77 (unsupported finite cyclic group). Invalid public keys must cause association to fail, which is a defence against malformed-point attacks.

For elliptic-curve groups, the hash used in key derivation depends on the size of the curve prime: SHA-256 up to 256 bits, SHA-384 up to 384 bits, and SHA-512 above that. For finite-field groups the thresholds are 2048 and 3072 bits. This keeps the hash strength matched to the group strength.

## Association and key derivation

```mermaid
sequenceDiagram
    participant C as Client
    participant A as AP
    C->>A: Probe request / receive beacon with OWE AKM suite
    C->>A: 802.11 Open System Authentication request
    A->>C: Authentication response OK
    C->>A: Association Request with DH Parameter element client public key
    A->>C: Association Response with DH Parameter element AP public key
    Note over C,A: Both compute z, prk, PMK, and PMKID
    A->>C: 4-Way Handshake message 1 using OWE PMK
    C->>A: Message 2, Message 3, Message 4
    Note over C,A: Encrypted data frames with CCMP or GCMP
```

Reading the diagram: OWE uses ordinary Open System authentication, so the first two frames look exactly like a legacy open network. The difference appears in the association exchange, which carries the DH Parameter element. After association both sides compute the same PMK and run the standard four-way handshake ([[WPA2]]).

The RFC 8110 derivation is:

```text
z   = F(DH(x, Y))
prk = HKDF-extract(C | A | group, z)
PMK = HKDF-expand(prk, "OWE Key Generation", n)
PMKID = Truncate-128(Hash(C | A))
```

Here `x` is the local private key and `Y` the peer's public key; `F` maps a curve point to a scalar (the x-coordinate) or is the identity for finite-field groups. `C` and `A` are the client and AP public keys from the association frames, and HKDF is defined in RFC 5869. The intermediate values `z` and `prk` should be deleted once the PMK is generated. The four-way handshake then derives the KCK, KEK, and traffic keys exactly as in WPA2; the hash chosen above determines their lengths, for example HMAC-SHA-256 with a 128-bit KCK and AES key wrap with a 128-bit KEK for group 19.

OWE supports PMK caching: a client that includes a cached PMKID in its association request may receive that PMKID in the response without a new DH Parameter element, avoiding a fresh exchange. The client must ignore a PMKID it did not request and must fall back to a full exchange when the AP does not recognise the cached value.

## Comparison with open, public PSK, and WPA3-Personal

| Mode | Encryption | Authentication | Passive eavesdropping | Active impostor | Client setup |
|---|---|---|---|---|---|
| Open | None | None | Possible | Possible | None |
| Open with public PSK | Yes, but keys derivable by anyone | Shared public secret | Possible | Possible | Enter the posted key |
| OWE (Enhanced Open) | Yes, per-session keys | None | Prevented | Possible | None |
| WPA3-Personal / SAE | Yes | Password with SAE | Prevented | Resisted when password is strong | Enter a private password |
| Enterprise 802.1X | Yes | Per-user or per-device | Prevented | Resisted with server validation | Provision credentials/certificate |

The key distinction is that OWE provides confidentiality against a passive attacker but no identity assurance. RFC 8110 states this explicitly and recommends application-level security (for example TLS or a VPN) for end-to-end protection. It also states that OWE is not a replacement for any authenticated IEEE 802.11 protocol.

## Transition modes

RFC 8110's implementation guidance says that when OWE replaces an existing open network or a public-PSK network, the operator should create an additional BSSID or a separate SSID for OWE and keep both running until most clients have moved. Wi-Fi Alliance Enhanced Open defines a transition mode that makes this easier: an open SSID beacon advertises the hidden OWE network's SSID and BSSID so capable clients can discover and prefer it, while legacy clients continue on the open SSID. Verify the exact information element and behaviour against the current Wi-Fi Alliance documentation and your AP vendor, because implementations differ.

A transition network has an important limitation: while the open SSID still exists, an attacker can advertise that open SSID and lure clients onto an unencrypted network. The security benefit of OWE is only realised when the open fallback is retired or clients are configured to refuse it.

## Practical configuration and verification

Assume Ubuntu 24.04, `hostapd` 2.11, a lab AP you own, and a client on `192.168.56.0/24`.

OWE-only SSID:

```ini
# /etc/hostapd/hostapd.conf - OWE lab SSID
interface=wlan0
driver=nl80211
ssid=Lab-Enhanced-Open
hw_mode=g
channel=6

# OWE key management with PMF required
wpa_key_mgmt=OWE
ieee80211w=2
owe_groups=19
```

`wpa_key_mgmt=OWE` selects the OWE AKM, `ieee80211w=2` requires PMF, and `owe_groups=19` selects the mandatory 256-bit elliptic curve group. Some builds also accept additional groups; check the shipped `hostapd.conf` example for your version.

A transition configuration adds an open BSS that advertises the OWE BSS:

```ini
# Open transition BSS pointing to the OWE network
bss=wlan0_0
ssid=Lab-Open-Legacy
wpa_key_mgmt=NONE
owe_transition_bssid=<OWE-BSSID>
owe_transition_ssid="Lab-Enhanced-Open"
```

Angle brackets mark a value you must replace with your own lab OWE BSSID. Confirm the exact option names and format in your version's `hostapd.conf` example; transition options have changed across releases.

Client side with [[wpa_supplicant]]:

```ini
network={
    ssid="Lab-Enhanced-Open"
    key_mgmt=OWE
    ieee80211w=2
}
```

During a transition you may need a second network block with `key_mgmt=NONE` for the legacy SSID, but prefer removing it as soon as client support allows.

> [!warning]+ Access-affecting change
>
> Replacing an open SSID with OWE disconnects clients that do not support OWE, and enabling PMF blocks those without PMF. Pilot on a lab SSID, keep `/etc/hostapd/hostapd.conf.good`, and roll back with `sudo systemctl stop hostapd`, `sudo cp /etc/hostapd/hostapd.conf.good /etc/hostapd/hostapd.conf`, then `sudo systemctl start hostapd`.

Verification steps:

```bash
# Start the AP with debug output
sudo hostapd /etc/hostapd/hostapd.conf -d

# On the client, confirm OWE and completion
wpa_cli -i wlan0 status

# Confirm the radio is on the expected channel
iw dev wlan0 link
```

Illustrative output:

```text
# Example output (illustrative), hostapd 2.11
wlan0: STA aa:bb:cc:dd:ee:03 IEEE 802.11: associated
wlan0: STA aa:bb:cc:dd:ee:03 OWE: derived PMK
wlan0: STA aa:bb:cc:dd:ee:03 WPA: KEY_COMPLETED
```

```text
# Example output (illustrative), wpa_cli 2.11
ssid=Lab-Enhanced-Open
wpa_state=COMPLETED
key_mgmt=OWE
ieee80211w=2
```

In a capture of your own AP ([[Wireshark-for-Wireless]]), check that the beacon's RSNE contains the OWE AKM selector (OUI `00-0F-AC`, suite type 18) and that MFPR is set, and that association frames carry the Diffie-Hellman Parameter element with element ID 255 and extension 32. Wireshark field names for AKM selectors vary by version, so use the decoded RSNE view rather than assuming a fixed display-filter name.

Common errors: client associates but gets no IP (check DHCP and that the four-way handshake completed), `WPA: 4-Way Handshake failed` (PMK mismatch or a driver bug), status code 77 in the association response (group not supported; try group 19), and clients falling back to the open SSID (OWE support missing or transition advertisement wrong).

## OWE in 6 GHz and with captive portals

The 6 GHz band ([[6-GHz-Band]]) permits only WPA3 or OWE security modes; legacy WPA2 and open networks are not allowed there. If you plan to use 6 GHz, OWE is a legitimate way to offer a passwordless network without falling back to an open SSID. Confirm that the AP, the regulatory domain, and the client all support 6 GHz and OWE together with `iw phy`, `iw reg get`, and the client's status output.

A captive portal can be combined with OWE: the link is encrypted, but the portal still controls access to the upstream network and may require an HTTP redirect before authentication. Some client operating systems probe for a captive portal with plain HTTP requests, which work over an encrypted link but still require DNS and gateway reachability. Test the combination in the lab with your own AP, because portal detection behaviour differs between operating systems. A portal does not add authentication of the AP; the evil-twin limitation described earlier still applies.

## PMK caching and reconnection behaviour

OWE supports PMK caching as specified in RFC 8110. A client that includes a cached PMKID in its association request and receives the matching PMKID in the response skips the Diffie-Hellman Parameter element and proceeds straight to the four-way handshake. This reduces association latency for a client that moves between APs sharing the same cached PMK or reconnects after a brief sleep. The client must ignore a PMKID it did not request and must fall back to a full OWE association when the AP does not recognise it.

In a lab, compare association time with and without PMK caching and record the result. If a client repeatedly falls back to full association, check that the AP is the same one holding the cache and that the cache lifetime has not expired. This behaviour is analogous to the caching used with enterprise EAP and is discussed more broadly in [[Secure-Roaming]].

## Level 5: operational guidance

OWE is a good fit for guest, café, campus-visitor, and public-sector networks where credentials are impractical. It should not be chosen for staff networks, where [[Enterprise-Wi-Fi-Authentication]] gives identity and revocation. For a transitional period, monitor the ratio of OWE to open associations and the number of status-code-77 failures, and include this in [[Wireless-Monitoring]] dashboards. Because OWE does not authenticate the AP, pair it with client-side guidance to use TLS or a VPN, and treat evil-twin detection ([[Rogue-AP-Detection]]) as a continuing control. [[Wireless-Security-Auditing]] should verify that the open fallback is actually retired, not merely still advertised.

## Summary

OWE (RFC 8110, Wi-Fi Enhanced Open) adds unauthenticated encryption to open Wi-Fi. The AP advertises the OWE AKM suite in beacons; the client and AP exchange Diffie-Hellman public keys in association frames using the DH Parameter element (element ID 255, extension 32), derive a PMK with HKDF, and run the normal four-way handshake. Group 19 must be supported and PMF is required. OWE defeats passive eavesdropping but not an active impostor, so use it only where authentication is impractical, plan a transition with a separate BSSID or SSID, and retire the open fallback.

## References

- [RFC 8110: Opportunistic Wireless Encryption](https://www.rfc-editor.org/rfc/rfc8110) — IETF, March 2017. Accessed 2026-11-24.
- [RFC 9672: updates to RFC 8110](https://www.rfc-editor.org/rfc/rfc9672) — IETF, current. Accessed 2026-11-24.
- [RFC 7435: Opportunistic Security: Some Protection Most of the Time](https://www.rfc-editor.org/rfc/rfc7435) — IETF, December 2014. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, May 2010. Accessed 2026-11-24.
- [Wi-Fi Enhanced Open](https://www.wi-fi.org/discover-wi-fi/wi-fi-enhanced-open) — Wi-Fi Alliance, current. Accessed 2026-11-24.
- [hostapd.conf example configuration file](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostapd / Jouni Malinen, current. Accessed 2026-11-24.
- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-24.
