---
title: wpa_supplicant
aliases:
  - wpa_supplicant Configuration
  - wpa_cli Guide
  - Linux Wireless Supplicant
tags:
  - wireless-security
  - tool
  - wpa-supplicant
  - linux
  - enterprise
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# wpa_supplicant

> [!info]+ Key idea
>
> `wpa_supplicant` is the Linux client (supplicant) software that negotiates authentication and key management with an AP. Its configuration blocks define which network to join, whether to use PSK, SAE, or 802.1X/EAP, and which certificates and credentials to present. `wpa_cli` inspects and controls the running process.

> [!warning]+ Authorized use only
>
> Connect only to APs you own or are authorised to use, with dummy lab credentials. Do not use wpa_supplicant to probe, associate with, or test credentials against networks you do not control.

## Purpose and authorized use

wpa_supplicant implements the client side of WPA2 and WPA3 security, the [[WPA2]] four-way handshake, SAE for [[WPA3-Personal]], and the [[IEEE-802.1X]] supplicant role for enterprise networks. It is the standard supplicant on Linux and the basis of many test utilities.

Defensive uses in this module:

- Verify that a lab AP advertises and enforces the intended security mode ([[Secure-Access-Point-Configuration]]).
- Test WPA3-SAE and transition-mode behaviour from the client side ([[WPA3-Deployment]]).
- Connect to an enterprise WLAN with EAP-TLS or PEAP ([[802.1X-Deployment]], [[Strong-Wireless-Authentication]]).
- Test roaming with 802.11r settings ([[Secure-Roaming]]).
- Provide client-side evidence for [[Wireless-Security-Auditing]].

## Architecture

```mermaid
flowchart TB
    CFG["wpa_supplicant.conf network blocks"] --> SUP["wpa_supplicant daemon"]
    CLI["wpa_cli control interface"] <--> SUP
    DBUS["D-Bus interface (used by NetworkManager)"] <--> SUP
    SUP <-->|"EAPOL frames via nl80211"| DRV["Wireless driver / interface"]
    DRV <--> AP["Access point (your lab AP)"]
    AP <-->|"EAP relay"| RAD["RADIUS server (enterprise)"]
    CERT["CA / client certificates and keys"] --> SUP
```

Key ideas:

- wpa_supplicant uses the `nl80211` driver interface on modern Linux. Older `wext` drivers are deprecated.
- The control interface is a Unix socket (defined by `ctrl_interface=`) that `wpa_cli` uses.
- NetworkManager also drives wpa_supplicant through D-Bus; `nmcli` is a higher-level way to manage connections on desktop systems.
- For enterprise authentication, the supplicant holds certificates and credentials and runs the [[EAP]] method locally; the AP merely relays messages to RADIUS.

## Installation and dependencies

Assumed platform: Ubuntu 24.04.

```bash
sudo apt update
sudo apt install wpasupplicant wpagui network-manager
```

Dependencies: a wireless adapter with managed-mode support (ordinary client adapters work), the nl80211 kernel interface, and certificates if using EAP-TLS. Verify the interface name with:

```bash
iw dev
```

## Configuration file structure

The main file is `/etc/wpa_supplicant/wpa_supplicant.conf`. Global settings appear at the top; each `network={ }` block describes one network. Protect the file because it can contain password-equivalent material:

```bash
sudo chmod 600 /etc/wpa_supplicant/wpa_supplicant.conf
```

Global settings commonly include:

```ini
ctrl_interface=/var/run/wpa_supplicant
update_config=1
country=US
```

- `ctrl_interface` defines the control socket used by `wpa_cli`.
- `update_config=1` allows wpa_supplicant to save changes back to the file.
- `country` sets the regulatory domain; use your correct two-letter code ([[Secure-Access-Point-Configuration]]).

### Example 1: WPA2-Personal client

```ini
network={
    ssid="Lab-Secure"
    key_mgmt=WPA-PSK
    psk="Lab-Only-Password-123"
    pairwise=CCMP
    ieee80211w=1
}
```

- `key_mgmt=WPA-PSK` selects PSK authentication.
- `psk` is the passphrase. For a file that does not contain the clear-text passphrase, generate a hashed version with `wpa_passphrase "Lab-Secure" "Lab-Only-Password-123"` and paste the resulting `psk=` line.
- `pairwise=CCMP` requires AES.
- `ieee80211w=1` marks PMF as optional/capable; use `2` when the AP requires it.

### Example 2: WPA3-SAE client with legacy fallback

```ini
network={
    ssid="Lab-Transition"
    key_mgmt=SAE WPA-PSK
    sae_password="Lab-Only-Password-123"
    psk="Lab-Only-Password-123"
    ieee80211w=1
    pairwise=CCMP
}
```

Listing both `SAE` and `WPA-PSK` lets the client join a transition-mode AP during migration. Once the AP is SAE-only, reduce to `key_mgmt=SAE` and `ieee80211w=2` ([[WPA3-Deployment]]).

### Example 3: enterprise EAP-TLS client

```ini
network={
    ssid="Lab-Enterprise"
    key_mgmt=IEEE8021X
    eap=TLS
    identity="labuser"
    ca_cert="/etc/ssl/certs/lab-ca.pem"
    client_cert="/etc/ssl/certs/labuser-client.pem"
    private_key="/etc/ssl/private/labuser-client.key"
    private_key_passwd="Lab-Only-Password-123"
    ieee80211w=2
}
```

- `key_mgmt=IEEE8021X` selects enterprise key management.
- `eap=TLS` selects certificate-based EAP-TLS, which has no reusable password.
- `identity` is the outer identity.
- `ca_cert` is the trusted CA used to validate the RADIUS server. Never omit it or accept arbitrary servers.
- `client_cert` and `private_key` are the client's credentials; `private_key_passwd` protects the key at rest. See [[Strong-Wireless-Authentication]] and [[RADIUS-Configuration]].

### Example 4: PEAP/MSCHAPv2 client

```ini
network={
    ssid="Lab-Enterprise"
    key_mgmt=IEEE8021X
    eap=PEAP
    identity="labuser"
    password="Lab-Only-Password-123"
    ca_cert="/etc/ssl/certs/lab-ca.pem"
    phase2="auth=MSCHAPV2"
}
```

Server certificate validation through `ca_cert` is essential to resist evil twins ([[Evil-Twin-Attacks]]).

### Example 5: fast roaming client

```ini
network={
    ssid="Lab-Roam"
    key_mgmt=WPA-PSK FT-PSK
    psk="Lab-Only-Password-123"
    ieee80211w=2
    ft_over_ds=1
}
```

`FT-PSK` advertises 802.11r support; `ft_over_ds=1` uses the wired distribution system for the roam exchange ([[Secure-Roaming]]).

## Running and controlling wpa_supplicant

Foreground with debugging (best for learning and troubleshooting):

```bash
sudo wpa_supplicant -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf -d
```

- `-i` selects the interface.
- `-c` selects the config file.
- `-d` enables debug output. Use `-B` to run as a daemon instead.

In another terminal, inspect state:

```bash
# Overall status
wpa_cli -i wlan0 status

# Trigger a scan and list results
wpa_cli -i wlan0 scan
wpa_cli -i wlan0 scan_results

# Apply a configuration change without restarting
wpa_cli -i wlan0 reconfigure
```

Illustrative successful status:

```text
# Example output (illustrative), wpa_cli 2.11
bssid=aa:bb:cc:dd:ee:01
ssid=Lab-Secure
wpa_state=COMPLETED
key_mgmt=WPA-PSK
ieee80211w=1
```

`wpa_state=COMPLETED` means the association and key exchange finished. During troubleshooting you may see `AUTHENTICATING`, `4WAY_HANDSHAKE`, or `GROUP_HANDSHAKE`; a state that sticks at one of these points identifies the failing phase.

Illustrative EAP success lines:

```text
# Example output (illustrative), wpa_supplicant 2.11 debug
CTRL-EVENT-EAP-STARTED EAP authentication started
CTRL-EVENT-EAP-METHOD EAP vendor 0 method 13 (TLS) selected
CTRL-EVENT-EAP-SUCCESS EAP authentication completed successfully
WPA: KEY_COMPLETED
```

## Using nmcli and iw alongside wpa_supplicant

On desktop Ubuntu, NetworkManager often manages Wi-Fi. `nmcli` is a convenient high-level client:

```bash
# List visible Wi-Fi networks (own environment only)
nmcli dev wifi list

# Connect to the lab network
nmcli dev wifi connect "Lab-Secure" password "Lab-Only-Password-123"

# Show active connections
nmcli con show --active
```

`iw` gives lower-level radio detail:

```bash
# Show link to the connected AP
iw dev wlan0 link

# Show supported capabilities
iw phy
```

Use `iw dev wlan0 link` to read channel, frequency, signal in dBm, and transmit bitrate after connecting ([[Wireless-Monitoring]]). When using NetworkManager, avoid also running wpa_supplicant manually on the same interface; the two will compete for control.

## Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| `CTRL-EVENT-AUTH-REJECTED` | Wrong credentials or RADIUS policy | Check credentials and RADIUS log |
| `4-Way Handshake failed` | Wrong passphrase | Verify PSK on both sides |
| `SSL: Certificate verification failed` | Wrong CA, expired cert, name mismatch | Check `ca_cert` and server certificate |
| `wpa_state=SCANNING` forever | Wrong SSID or AP out of range | Check `scan_results`, channel, and regulatory domain |
| `Could not read interface` | Wrong interface name | Confirm with `iw dev` |
| `Failed to connect to control socket` | Wrong `ctrl_interface` or daemon not running | Start daemon; check socket path |

## Defensive use and legal limits

wpa_supplicant is used defensively as a controlled lab client: confirm that your AP enforces the expected security mode, validate enterprise certificate configuration, test migration behaviour, and verify roaming. Connect only to your own APs. Do not use it to test credentials against networks you do not own, do not leave real user credentials in config files, and store private keys with restrictive permissions. Keep the configuration file out of version control unless secrets are externalised.

## Summary

wpa_supplicant is the Linux client for WPA2, WPA3-SAE, and 802.1X/EAP. Build `network={}` blocks for PSK, SAE with fallback, EAP-TLS, PEAP, or FT roaming, protect the file, and run with `-d` while observing `wpa_cli status`, `scan_results`, and `reconfigure`. Use `iw` and `nmcli` for radio detail and connection management. Validate server certificates, connect only to your own APs, and treat configuration files as sensitive material.

## References

- [wpa_supplicant project page](https://w1.fi/wpa_supplicant/) — Jouni Malinen, current. Accessed 2026-11-23.
- [wpa_supplicant.conf example configuration file](https://w1.fi/cgit/hostap/plain/wpa_supplicant/wpa_supplicant.conf) — wpa_supplicant / Jouni Malinen, current. Accessed 2026-11-23.
- [NetworkManager nmcli documentation](https://networkmanager.dev/docs/api/latest/nmcli.html) — NetworkManager project, current. Accessed 2026-11-23.
- [iw utility documentation](https://www.kernel.org/pub/software/network/iw/) — Linux Kernel Organization, current. Accessed 2026-11-23.
- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
