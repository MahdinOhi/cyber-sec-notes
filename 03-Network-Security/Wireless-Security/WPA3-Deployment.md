---
title: WPA3 Deployment
aliases:
  - Deploying WPA3
  - WPA3 Migration Guide
  - SAE and PMF Rollout
tags:
  - wireless-security
  - defense
  - wpa3
  - sae
  - migration
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# WPA3 Deployment

> [!info]+ Key idea
>
> WPA3 replaces the pre-shared-key handshake with SAE (Simultaneous Authentication of Equals), a password-authenticated key exchange that resists offline dictionary attacks, and it makes Protected Management Frames mandatory. Deploying it is mostly a client-compatibility and migration problem: plan the transition mode carefully, then remove the legacy fallback.

> [!warning]+ Authorized use only
>
> All configuration below is for an AP and clients you own, in an isolated lab such as a `192.168.56.0/24` network. Do not test association or capture handshakes from networks you do not administer.

## What WPA3 actually changes

[[WPA3]] describes the standard in full; this note focuses on deploying it. Wi-Fi Alliance introduced WPA3 in 2018 as the successor to [[WPA2]]. The personal variant, WPA3-Personal (certified as WPA3-SAE), replaces the Pre-Shared Key (PSK) handshake of [[WPA2-Personal]] with SAE, defined in IEEE 802.11 as the Dragonfly key exchange. The enterprise variant, [[WPA3-Enterprise]], builds on [[IEEE-802.1X]] and adds an optional 192-bit security mode for high-value networks. WPA3 also makes [[Protected-Management-Frames]] mandatory and, for open networks, introduces [[OWE]] (Opportunistic Wireless Encryption) through the "Wi-Fi Enhanced Open" certification.

The key practical differences are:

- SAE is resistant to passive offline dictionary attacks. In WPA2-Personal, an attacker who captures the four-way handshake can test password guesses offline, at high speed, without further interaction (see [[Wireless-Password-Attacks]]). In SAE, an attacker must interact with the network for every guess, and a wrong guess is not revealed by passive observation.
- SAE provides forward secrecy for the session keys, so capturing traffic today does not allow decryption later if the password is learned.
- PMF is required, so forged deauthentication and disassociation frames are rejected. This removes the foundation of [[Deauthentication-Attacks]] and many [[Management-Frame-Attacks]].
- WPA3-Enterprise 192-bit mode mandates stronger cryptography (for example GCMP-256 and ECDSA/ECDH) for sensitive environments.

### The SAE exchange at a glance

SAE uses a "commit" and "confirm" exchange before the normal four-way handshake. Both sides derive a shared secret from the password using a mathematical group, then exchange commitments and confirmations that prove knowledge of the password without revealing it.

```mermaid
sequenceDiagram
    participant STA as Client supplicant
    participant AP as AP authenticator
    STA->>AP: SAE Commit (scalar + element from password and group)
    AP->>STA: SAE Commit (its own scalar + element)
    STA->>AP: SAE Confirm (hash proof)
    AP->>STA: SAE Confirm (hash proof)
    Note over STA,AP: Both sides now share a high-entropy PMK
    AP->>STA: 4-Way Handshake Message 1 (ANonce)
    STA->>AP: 4-Way Handshake Message 2 (SNonce + MIC)
    AP->>STA: 4-Way Handshake Message 3 (GTK + MIC)
    STA->>AP: 4-Way Handshake Message 4 (MIC)
    Note over STA,AP: Data traffic encrypted with CCMP or GCMP
```

The commit values are derived from the password and a random number using an elliptic-curve or finite-field group. An observer cannot test a passwordguess offline from these values alone. The confirm step proves both parties computed the same secret. Only after that does the familiar four-way handshake distribute the group temporal key (GTK). [[WPA2]] gives the packet-level detail of that handshake.

> [!note]+ Why this matters defensively
>
> In WPA2-Personal, the security of the network equals the quality of the passphrase, and an attacker gets unlimited offline guesses. In WPA3-SAE, the same passphrase is far more resistant because the attacker must interact and can be rate-limited or detected. This is a protocol-level improvement that no amount of WPA2 configuration can replicate.

## Modes you can deploy

| Mode | Client support | Security | Recommended use |
|---|---|---|---|
| WPA3-Personal (SAE) only | Clients from roughly 2019 onward | Strongest personal mode | Labs, home, new deployments |
| WPA2/WPA3 transition | WPA2 and WPA3 clients | Weaker; downgrade possible | Temporary migration only |
| WPA2-Personal (CCMP) only | Nearly universal | Acceptable with a long passphrase | Legacy fallback with a dated exit plan |
| WPA3-Enterprise | 802.1X-capable clients | Strong, per-user identity | Campus and corporate |
| WPA3-Enterprise 192-bit | Clients supporting the mode | Highest, mandated crypto | Government and high-value data |
| OWE (Enhanced Open) | Newer clients | Encrypts open networks without a password | Cafés, guest networks without portal |

The "transition" mode, also called WPA2/WPA3 mixed mode, allows both PSK and SAE clients on one SSID using the same passphrase. It is the main source of WPA3 migration pain because it keeps the offline-dictionary weakness alive. An attacker who can force a victim onto the WPA2 path (for example by impersonating the AP with WPA2-only beacons) can capture a WPA2 four-way handshake and attack it offline. This is often called a downgrade attack. Use transition mode only as a temporary bridge, and monitor how many clients still use the WPA2 path.

> [!important]+ PMF is not optional in WPA3
>
> WPA3 requires PMF (`ieee80211w=2` in `hostapd`). Transition mode cannot safely set PMF to required if any WPA2 clients in the network lack PMF support, because those clients will fail to associate. This is the core compatibility tension: the safest mode (WPA3-only, PMF required) is exactly the mode that older clients cannot join.

## Prerequisites and compatibility checks

Before changing an AP:

1. Inventory your clients. Note operating system, Wi-Fi chipset, and age. Printers, IoT sensors, older handhelds, and embedded Linux devices are the usual blockers.
2. Confirm the AP firmware or driver supports WPA3/SAE. On Linux this means a recent `hostapd` (2.9 or later has SAE support, but use a current 2.10/2.11 build) and a driver that supports the required AKM suite.
3. Confirm the client supplicant supports SAE. `wpa_supplicant` 2.9+ does; Windows 10/11 and modern Android/iOS do. See [[wpa_supplicant]].
4. Check regulatory settings with `iw reg get` and confirm the chosen channel and band are legal. Some 6 GHz features require WPA3; this is a reason to move forward, not a blocker.
5. Take a backup of the running configuration and confirm you can reach the AP by a wired path if wireless access breaks.

## Practical rollout: hostapd examples

Assume Ubuntu 24.04, `hostapd` 2.11, interface `wlan0`, and a lab SSID. The minimal WPA2 baseline is in [[Secure-Access-Point-Configuration]]; the changes below move it to WPA3.

### Step 1: WPA3-Personal (SAE) only

```ini
# /etc/hostapd/hostapd.conf - WPA3-Personal only
interface=wlan0
driver=nl80211
ssid=Lab-WPA3
hw_mode=g
channel=6
ieee80211n=1

# WPA3-Personal: SAE key management, PMF required
wpa=2
wpa_key_mgmt=SAE
rsn_pairwise=CCMP
sae_password=Lab-Only-Password-123
ieee80211w=2

# Group rekey interval in seconds (600 = 10 minutes)
wpa_group_rekey=600
ap_isolate=1
auth_algs=1
```

Important lines:

- `wpa_key_mgmt=SAE` selects SAE rather than PSK. The `sae_password` setting provides the passphrase. Some builds also accept `wpa_passphrase` for SAE, but `sae_password` is explicit and avoids ambiguity.
- `ieee80211w=2` makes PMF required. With SAE this is correct; with legacy clients it will break association.
- `rsn_pairwise=CCMP` mandates AES-CCMP. WPA3 does not permit TKIP.
- `wpa_group_rekey=600` rotates the group key every ten minutes, limiting the amount of traffic encrypted under one key. Shorter intervals increase authentication load slightly.

Start with debug output and watch a lab client associate:

```bash
sudo hostapd /etc/hostapd/hostapd.conf -d
```

Illustrative successful output:

```text
# Example output (illustrative), hostapd 2.11
wlan0: STA aa:bb:cc:dd:ee:03 IEEE 802.11: associated
wlan0: STA aa:bb:cc:dd:ee:03 SAE: accept
wlan0: STA aa:bb:cc:dd:ee:03 WPA: KEY_COMPLETED
```

`SAE: accept` confirms the SAE exchange; a failure shows `SAE: authentication failed` with a reason. Enable the service only after the lab test passes:

```bash
sudo systemctl enable hostapd
```

### Step 2: temporary WPA2/WPA3 transition mode

```ini
# /etc/hostapd/hostapd.conf - TEMPORARY migration config
interface=wlan0
driver=nl80211
ssid=Lab-Transition
hw_mode=g
channel=6

# Both PSK (WPA2) and SAE (WPA3) on one SSID
wpa=2
wpa_key_mgmt=WPA-PSK SAE
rsn_pairwise=CCMP
wpa_passphrase=Lab-Only-Password-123
sae_password=Lab-Only-Password-123

# PMF capable, not required, so legacy clients can join
ieee80211w=1
```

This configuration lets both client types associate. Note the trade-off explicitly: any client on the WPA2 path remains vulnerable to offline dictionary attack, and PMF in optional mode means forged management frames are not universally rejected. Track the count of PSK clients and schedule the switch to SAE-only. A practical way to measure is to review `hostapd` logs for `WPA: KEY_COMPLETED` events without a preceding `SAE: accept`, or to query associated stations per AKM if your controller exposes that field.

> [!warning]+ Transition mode is a bridge, not a destination
>
> Leaving a network in transition mode indefinitely negates most of WPA3's benefit. Write the removal date into the change record and verify the legacy client count has reached zero before switching to SAE-only and `ieee80211w=2`.

### Step 3: connected client configuration

On the client side, configure `wpa_supplicant` to attempt SAE and fall back to PSK during the migration:

```ini
# /etc/wpa_supplicant/wpa_supplicant.conf - WPA3 client with fallback
ctrl_interface=/var/run/wpa_supplicant
update_config=1
country=US

network={
    ssid="Lab-WPA3"
    key_mgmt=SAE WPA-PSK
    psk="Lab-Only-Password-123"
    sae_password="Lab-Only-Password-123"
    ieee80211w=1
    pairwise=CCMP
}
```

[[wpa_supplicant]] explains each field. After the AP moves to SAE-only, tighten the client to `key_mgmt=SAE` and `ieee80211w=2`. Reload with:

```bash
sudo wpa_cli -i wlan0 reconfigure
```

## Special cases

### WPA3-Enterprise and 192-bit mode

For enterprise networks, WPA3-Enterprise continues to use [[IEEE-802.1X]] with an [[EAP]] method and a [[RADIUS]] server, so each user gets unique credentials. The optional 192-bit mode raises the cryptographic floor (for example GCMP-256, SHA-384-based key derivation, and certificate-based EAP methods with strong curves). It is specified for government and high-assurance environments. The cost is client support: many common devices do not implement it. Deploy it only on a dedicated SSID after a compatibility pilot, and ensure the RADIUS server and certificates meet the required strength. See [[Enterprise-Wi-Fi-Security]] and [[Strong-Wireless-Authentication]].

### Open networks and OWE

A traditional "open" network sends data unencrypted, which [[Wireless-Eavesdropping]] exploits. OWE ([[OWE]], certified as Wi-Fi Enhanced Open) performs an unauthenticated Diffie-Hellman exchange so each client gets an encrypted link even though there is no password. It does not authenticate the network, so an [[Evil-Twin-Attacks|evil twin]] is still possible, but passive eavesdropping is stopped. Where a captive portal is not required, prefer OWE over a truly open SSID.

### 6 GHz

The 6 GHz band requires WPA3 or OWE; WPA2 is not permitted there. If you plan to use [[6-GHz-Band]], WPA3 deployment is a prerequisite rather than an option. Confirm the regulatory domain and hardware support with `iw phy` and `iw reg get` (see [[Secure-Access-Point-Configuration]]).

## Verification and rollback

Verification checklist:

1. `hostapd -d` log shows `SAE: accept` and `WPA: KEY_COMPLETED` for a lab client.
2. `wpa_cli -i wlan0 status` on the client shows `key_mgmt=SAE` and `wpa_state=COMPLETED`.
3. A passive capture of your own AP (with [[Wireshark-for-Wireless]] or [[Aircrack-ng]]) shows the AKM suite for SAE and the PMF capability bit set in beacons.
4. A deauthentication test against your own lab client fails once PMF is required. Do not perform this against any network you do not own; use a lab AP and observe that the client ignores forged frames. Record the result as evidence.
5. Throughput and roam time are measured and acceptable; see [[Secure-Roaming]].

Rollback procedure:

```bash
# Stop the running AP cleanly
sudo systemctl stop hostapd

# Restore the previous known-good configuration
sudo cp /etc/hostapd/hostapd.conf.good /etc/hostapd/hostapd.conf

# Restart and verify
sudo systemctl start hostapd
sudo hostapd_cli -i wlan0 get_config
```

Always keep `/etc/hostapd/hostapd.conf.good` from before the change. If a client population cannot move, return to WPA2-Personal with a long passphrase and PMF optional, then re-plan the migration; that state is not ideal but is better than an unusable network.

## Trade-offs and failure scenarios

| Choice | Benefit | Cost |
|---|---|---|
| SAE-only | No offline dictionary attack, forward secrecy | Older clients cannot join |
| Transition mode | Supports all clients temporarily | Downgrade and offline-attack exposure remains |
| PMF required | Stops forged deauth/disassoc | Clients without PMF cannot associate |
| 192-bit enterprise mode | Highest assurance | Limited client support, certificate complexity |
| Shorter group rekey | Less data under one key | Slight authentication overhead |
| OWE for open SSIDs | Passive eavesdropping prevented | No network authentication; evil twin still possible |

Common failures include a passphrase mismatch between `wpa_passphrase` and `sae_password`, a supplicant that lists `SAE` but not `WPA-PSK` when connecting to a transition SSID, and a driver that advertises AP mode but not the SAE AKM. Each is visible in the debug log, so always start with `-d`.

## Summary

WPA3 deployment replaces PSK with SAE, makes PMF mandatory, and therefore changes both security and compatibility. Inventory clients, build a WPA3-only SSID where possible, use WPA2/WPA3 transition only with a dated exit plan, and treat 192-bit enterprise mode and 6 GHz as special cases requiring their own compatibility checks. Verify with logs, `wpa_cli`, and passive captures of your own AP, and always keep a tested rollback configuration.

## References

- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current (802.11-2020 and amendments). Accessed 2026-11-23.
- [WPA3: Wi-Fi Alliance security certification](https://www.wi-fi.org/discover-wpa/wpa3) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [Wi-Fi Enhanced Open (OWE)](https://www.wi-fi.org/discover-wi-fi/wi-fi-enhanced-open) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [hostapd.conf example configuration file](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostapd / Jouni Malinen, current. Accessed 2026-11-23.
- [wpa_supplicant.conf example configuration file](https://w1.fi/cgit/hostap/plain/wpa_supplicant/wpa_supplicant.conf) — wpa_supplicant / Jouni Malinen, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [RFC 7664: Dragonfly Key Exchange](https://www.rfc-editor.org/rfc/rfc7664) — IETF, 2015. Accessed 2026-11-23.
