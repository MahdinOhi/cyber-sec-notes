---
title: Secure Roaming
aliases:
  - Secure Wi-Fi Roaming
  - Fast BSS Transition
  - 802.11r k v Roaming
tags:
  - wireless-security
  - defense
  - roaming
  - 802.11r
  - enterprise
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secure Roaming

> [!info]+ Key idea
>
> Roaming is when a client moves from one AP to another within the same wireless network. Secure roaming preserves authentication and encryption during that move without repeating a full EAP exchange, using key caching and the 802.11r/802.11k/802.11v amendments. The design goal is fast, secure handover rather than disconnect-and-reauthenticate.

> [!warning]+ Scope
>
> Configure and test roaming only on APs and clients you own, in a lab with at least two APs on the same SSID and VLAN. Dummy credentials only. Roaming changes can interrupt connections, so use a maintenance window.

## What roaming actually involves

A client decides to roam when the signal from its current AP becomes poor. It finds another AP with the same SSID, authenticates, and re-associates. In the simplest case, with WPA2-Personal, the client performs a new four-way handshake with the new AP. With WPA2-Enterprise, it may repeat the entire [[IEEE-802.1X]] / [[EAP]] exchange with the [[RADIUS]] server, which can take hundreds of milliseconds to seconds. During that time, voice calls stutter and applications pause.

[[Wireless-Association]] and [[Wireless-Authentication]] describe the normal association and authentication process; [[WPA2]] gives the handshake detail. Secure roaming optimises this without weakening security.

### Why security and speed conflict

The purpose of re-authentication is to prove identity and derive fresh keys. Shortcutting it is only safe if the key material can be carried securely from the old AP to the new one. Two approaches exist:

- Key caching: the client and network reuse keying material from the original authentication for a limited time and set of APs. This avoids a full EAP run.
- Fast BSS Transition (FT, 802.11r): a standardised mechanism that derives a new session key on the fly from a hierarchy shared among APs in a mobility domain. This is faster and more secure than ad-hoc caching because keys are scoped and refreshed by defined rules.

```mermaid
sequenceDiagram
    participant STA as Client
    participant OLD as Current AP
    participant NEW as Target AP
    participant RAD as RADIUS server
    Note over STA,RAD: Initial full authentication (once)
    STA->>OLD: EAP exchange via RADIUS, 4-Way Handshake
    RAD-->>OLD: Accept + keying material (MSK)
    Note over STA,NEW: Roam using 802.11r FT (no full EAP)
    STA->>NEW: 802.11r FT Authentication Request (FTIE, nonce)
    NEW->>STA: FT Authentication Response (ANonce, R0KH/R1KH keys)
    STA->>NEW: Reassociation Request with key confirmation
    NEW->>STA: Reassociation Response + 4-Way Handshake (fast)
    Note over STA,NEW: Client now on target AP, session preserved
```

Reading the diagram: the expensive EAP exchange happens once. Subsequent roams use the FT information element (FTIE) and keys derived within a mobility domain, so the target AP can authenticate the client without asking RADIUS each time. The four-way handshake still runs, but with keys derived from FT rather than from a new EAP result.

## The relevant amendments

| Amendment | Name | What it does |
|---|---|---|
| 802.11r | Fast BSS Transition | Derives roaming keys quickly; reduces handover time |
| 802.11k | Radio Resource Measurement | Lets the AP provide a neighbour report so clients know which APs are nearby |
| 802.11v | BSS Transition Management | Lets the network suggest or steer a client to a better AP |
| PMK caching / OKC | Proprietary or standard caching | Reuses pairwise master keys for a short time across APs |

802.11r is the core security mechanism. 802.11k and 802.11v improve roaming decisions and are often described as "smart roaming" helpers; they do not by themselves secure the handover. Opportunistic Key Caching (OKC) is a vendor-specific precursor to 802.11r and should be preferred only where FT is unavailable.

## Security considerations

- Mobility domain: 802.11r defines a mobility domain, a group of APs that share keying material. A client can only roam within that domain. Scoping it to a building or floor limits the impact of a key compromise.
- Key holders: the R0 key holder (R0KH) and R1 key holder (R1KH) derivation must be configured consistently on all APs in the domain. Mismatched keys cause roaming failures.
- PMF interaction: [[Protected-Management-Frames]] protects the reassociation exchange. With 802.11r and PMF both enabled, management frames during the roam are authenticated. WPA3 requires PMF, so WPA3 deployments should use FT-SAE with PMF required.
- KRACK: the original KRACK attack ([[KRACK-Fundamentals]]) abused reinstallation of keys during the four-way handshake, including in FT handshakes. Client and AP patches that prevent nonce/key reinstallation are essential. Do not disable FT out of fear of KRACK; instead ensure both AP firmware and client software are patched.
- Replay and downgrade: FT messages are integrity-protected. Confirm that your implementation rejects unauthenticated FT information elements; this is why using current firmware matters.

## Practical lab configuration with hostapd

Assume Ubuntu 24.04, `hostapd` 2.11, two APs with wired uplinks on `10.0.0.0/24`, and the same SSID and VLAN on both. Configure FT with PSK first, then adapt for enterprise.

```ini
# /etc/hostapd/hostapd.conf - 802.11r FT-PSK (lab, both APs share these values)
interface=wlan0
driver=nl80211
ssid=Lab-Roam
hw_mode=g
channel=6

# Standard WPA2-Personal plus FT
wpa=2
wpa_key_mgmt=WPA-PSK FT-PSK
rsn_pairwise=CCMP
wpa_passphrase=Lab-Only-Password-123

# Protected Management Frames
ieee80211w=2

# 802.11r Fast BSS Transition
ieee80211r=1
mobility_domain=a1b2
r0_key_lifetime=10000
r1_key_holder=000102030405
r0kh=aa:bb:cc:dd:ee:01,ap1.lab,0123456789abcdef0123456789abcdef
r0kh=aa:bb:cc:dd:ee:02,ap2.lab,0123456789abcdef0123456789abcdef
r1kh=aa:bb:cc:dd:ee:01,aa:bb:cc:dd:ee:01,0123456789abcdef0123456789abcdef
r1kh=aa:bb:cc:dd:ee:02,aa:bb:cc:dd:ee:02,0123456789abcdef0123456789abcdef
pmk_r1_push=1
ft_over_ds=1

# 802.11k and 802.11v helpers
ieee80211k=1
rrm_neighbor_report=1
ieee80211v=1
bss_transition=1
```

Explanation of the important settings:

- `wpa_key_mgmt=WPA-PSK FT-PSK` advertises both normal PSK and FT-PSK key management so clients can choose FT. For enterprise, use `WPA-EAP FT-EAP` (or `FT-SAE` for WPA3-Personal).
- `ieee80211r=1` enables Fast BSS Transition.
- `mobility_domain=a1b2` is a four-hex-character identifier shared by all APs in the group. Clients only roam using FT within the same domain.
- `r0_key_lifetime` is the lifetime in seconds of the R0 key. A finite lifetime limits how long a captured key remains valid.
- `r0kh` and `r1kh` define the key holders for each AP. The first field is the AP's MAC address; the remaining fields identify the AP and the shared key in hexadecimal. The exact format must match your `hostapd` version: confirm against the `hostapd.conf` example file before copying this block, because syntax has varied between releases.
- `pmk_r1_push=1` allows the current AP to push the next key to the target AP, reducing delay.
- `ft_over_ds=1` makes the FT exchange pass over the wired distribution system rather than over the air. This is usually more reliable in multi-AP labs.
- `ieee80211k`, `rrm_neighbor_report`, `ieee80211v`, and `bss_transition` enable neighbour reports and BSS transition suggestions so clients find and choose the next AP quickly.

> [!important]+ Verify syntax for your version
>
> The `r0kh`/`r1kh` format and the names of some FT options have changed across `hostapd` releases. Always check the example `hostapd.conf` shipped with your version and confirm the daemon starts with `-d` before deploying to a second AP. An incorrect key-holder entry produces roaming failures that look like ordinary disconnections.

On the client, `wpa_supplicant` must advertise FT support:

```ini
# /etc/wpa_supplicant/wpa_supplicant-roam.conf - FT client (lab)
ctrl_interface=/var/run/wpa_supplicant
country=US

network={
    ssid="Lab-Roam"
    key_mgmt=WPA-PSK FT-PSK
    psk="Lab-Only-Password-123"
    ieee80211w=2
    ft_over_ds=1
}
```

For enterprise FT with EAP, extend the entry used in [[802.1X-Deployment]] with `key_mgmt=WPA-EAP FT-EAP` and the EAP settings. For WPA3-Personal, use `key_mgmt=SAE FT-SAE`.

## Verification

1. Start both APs with debug output and confirm `FT: ...` initialisation lines and `AP-ENABLED`.
2. Associate a client and confirm `wpa_cli -i wlan0 status` shows the expected `key_mgmt` including FT.
3. Move the client between APs (in a lab, you can walk with a laptop or attenuate one signal). Observe the AP logs for `FT` events and the absence of a full EAP exchange.
4. Measure the roam time. A packet capture with [[Wireshark-for-Wireless]] of your own APs can show the gap between the last data frame on AP1 and the first on AP2. Compare with and without FT to document the improvement.
5. Confirm security did not regress: `ieee80211w=2` remains active, and a client without PMF cannot associate.

Illustrative log extract:

```text
# Example output (illustrative), hostapd 2.11
wlan0: STA aa:bb:cc:dd:ee:03 IEEE 802.11: reassociated
wlan0: STA aa:bb:cc:dd:ee:03 WPA: FT authentication already completed - do not start 4-way handshake
```

Rollback:

```bash
sudo systemctl stop hostapd
sudo cp /etc/hostapd/hostapd.conf.pre-ft.good /etc/hostapd/hostapd.conf
sudo systemctl start hostapd
```

Remove `FT-*` from the client `key_mgmt` list as well, or the client may attempt a roam that the AP no longer supports.

## Trade-offs and failure scenarios

| Choice | Benefit | Cost |
|---|---|---|
| FT (802.11r) | Fast, secure handover | Requires consistent key-holder configuration on all APs |
| PMK caching / OKC | Simpler than FT | Vendor-specific, weaker guarantees |
| 802.11k/v neighbours | Better AP selection | Extra frames and client support required |
| FT over DS | Reliable in wired labs | Requires APs to be connected on the same network |
| Tighter mobility domain | Limits key scope | More domains mean more full authentications at boundaries |

Common failures include clients that do not support FT (they fall back to normal authentication, so coverage remains but roaming is slower), mismatched mobility-domain or key-holder values (roaming fails), and firmware vulnerable to key-reinstallation issues (patch required). Validate each with logs rather than guessing.

## Level 5: enterprise roaming

At enterprise scale, roaming is a property of the whole WLAN design:

- APs are grouped into mobility domains that correspond to physical areas; the RADIUS server and controller distribute FT keys consistently.
- 802.11k neighbour lists and 802.11v steering are enabled globally, with thresholds tuned for the client mix.
- Voice and real-time applications drive the roam-time target; a common design goal is handover fast enough that a call is not noticeable.
- Roaming metrics feed [[Wireless-Monitoring]] dashboards, and roam failures feed [[Wireless-Intrusion-Detection]] alerts when they indicate spoofed reassociation.
- Firmware and client patch levels are tracked because key-management vulnerabilities directly affect FT security ([[KRACK-Fundamentals]]).

## Summary

Secure roaming keeps a client authenticated and encrypted as it moves between APs. 802.11r provides fast key derivation within a mobility domain, 802.11k/v help clients choose the right AP, and PMF protects the management frames during the handover. Configure all APs consistently, verify with AP logs and a capture of your own network, keep firmware patched against key-reinstallation flaws, and keep a pre-FT configuration for rollback.

## References

- [IEEE 802.11r-2008: Fast Basic Service Set Transition](https://standards.ieee.org/ieee/802.11r/3653/) — IEEE, 2008. Accessed 2026-11-23.
- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [hostapd.conf example configuration file](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostapd / Jouni Malinen, current. Accessed 2026-11-23.
- [wpa_supplicant.conf example configuration file](https://w1.fi/cgit/hostap/plain/wpa_supplicant/wpa_supplicant.conf) — wpa_supplicant / Jouni Malinen, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
