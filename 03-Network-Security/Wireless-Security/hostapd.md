---
title: hostapd
aliases:
  - hostapd Daemon
  - hostapd.conf Guide
  - Linux Access Point Daemon
tags:
  - wireless-security
  - tool
  - hostapd
  - access-point
  - linux
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# hostapd

> [!info]+ Key idea
>
> `hostapd` is the Linux user-space daemon that turns a compatible wireless adapter into an access point and acts as the 802.1X authenticator. Its configuration file controls the SSID, band, channel, encryption suite, PMF, RADIUS connection, and advanced features such as dynamic VLANs and fast roaming.

> [!warning]+ Authorized use only
>
> Run hostapd only on hardware you own, on a lab network such as `192.168.56.0/24` or `10.0.0.0/24`. Starting an AP can interfere with existing wireless clients, and changing an interface's mode interrupts connections. Use a dedicated lab adapter and follow the rollback steps.

## Purpose and authorized use

hostapd implements the access-point functions of IEEE 802.11 in userspace: beacon generation, association handling, WPA/RSN key management, and, for enterprise networks, the 802.1X authenticator role that relays [[EAP]] to a [[RADIUS]] server. It does not provide DHCP or NAT by itself; a lab AP typically pairs it with `dnsmasq` for addressing and nftables/iptables for routing.

Defensive uses in this module:

- Build a lab AP to verify hardening settings ([[Secure-Access-Point-Configuration]]).
- Deploy WPA3-SAE and PMF and observe client behaviour ([[WPA3-Deployment]]).
- Act as an 802.1X authenticator for enterprise testing ([[802.1X-Deployment]]).
- Test guest SSIDs, client isolation, and dynamic VLAN assignment ([[Guest-Network-Isolation]], [[Wireless-Network-Segmentation]]).
- Configure 802.11r/k/v for roaming experiments ([[Secure-Roaming]]).

## Architecture

```mermaid
flowchart TB
    subgraph Kernel["Kernel and driver"]
        NL["nl80211 configuration API"]
        DRV["Wireless driver (AP mode capable)"]
        BR["Linux bridge / VLANs"]
    end
    subgraph User["User space"]
        HAP["hostapd daemon"]
        CLI["hostapd_cli control interface"]
        CFG["hostapd.conf"]
        RAD["RADIUS server (enterprise)"]
        DNS["dnsmasq: DHCP and DNS"]
    end
    CFG --> HAP
    HAP <-->|"management frames, keys"| NL
    NL <--> DRV
    DRV <--> BR
    HAP <-->|"RADIUS / EAP relay"| RAD
    CLI <-->|"control socket"| HAP
    DNS --- BR
```

Key components:

- `nl80211` is the modern kernel API for configuring wireless devices. The `driver=nl80211` line in the config selects it; older `wext` drivers are deprecated.
- The wireless driver must support AP mode. Check `iw phy` for `* AP` under supported interface modes.
- hostapd controls authentication and key management but relies on the bridge and IP stack for forwarding.
- `hostapd_cli` talks to the running daemon over a control socket, letting you inspect state without restarting.

## Installation and dependencies

Assumed platform: Ubuntu 24.04.

```bash
sudo apt update
sudo apt install hostapd dnsmasq iw iproute2
sudo systemctl unmask hostapd
```

Dependencies:

- A driver with AP mode support (verify with `iw phy`).
- `nl80211` support in the kernel (standard in modern Linux).
- For a full lab AP, `dnsmasq` for DHCP/DNS and nftables or iptables for routing and NAT.

Check hardware capability:

```bash
iw phy
iw dev
iw reg get
```

If `* AP` is missing from the interface modes, no configuration change will make that adapter an AP. The regulatory domain limits legal channels and power ([[Secure-Access-Point-Configuration]]).

## Configuration file structure

The main file is `/etc/hostapd/hostapd.conf`. It is organised as a flat list of `key=value` lines; sections starting with `bss=` define additional SSIDs on the same radio. Always start from the example `hostapd.conf` shipped with your version, because option names and syntax evolve.

### Example 1: WPA2-Personal baseline

```ini
# /etc/hostapd/hostapd.conf - WPA2-Personal lab AP
interface=wlan0
driver=nl80211
ssid=Lab-Secure
hw_mode=g
channel=6
ieee80211n=1

wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
wpa_passphrase=Lab-Only-Password-123
ieee80211w=1
ap_isolate=1
auth_algs=1
```

Explanation of the important lines:

- `interface`, `driver`: the radio and driver API.
- `ssid`: the network name.
- `hw_mode=g`, `channel=6`: 2.4 GHz band, non-overlapping channel 6.
- `ieee80211n=1`: enables 802.11n for better throughput.
- `wpa=2`: selects WPA2 (RSN). Never use `wpa=1` or WEP settings.
- `wpa_key_mgmt=WPA-PSK`: pre-shared key management.
- `rsn_pairwise=CCMP`: mandates AES-CCMP and excludes TKIP.
- `wpa_passphrase`: the lab-only passphrase; use a random 20+ character value in production.
- `ieee80211w=1`: PMF capable (optional). Move to `2` when all clients support it ([[Protected-Management-Frames]]).
- `ap_isolate=1`: blocks client-to-client forwarding ([[Wireless-Client-Isolation]]).
- `auth_algs=1`: enables WPA authentication, not shared-key WEP.

### Example 2: WPA3-Personal (SAE)

```ini
# WPA3-Personal changes only a few lines
interface=wlan0
driver=nl80211
ssid=Lab-WPA3
hw_mode=g
channel=6
wpa=2
wpa_key_mgmt=SAE
rsn_pairwise=CCMP
sae_password=Lab-Only-Password-123
ieee80211w=2
```

`wpa_key_mgmt=SAE` selects the Dragonfly-based exchange, `sae_password` provides the passphrase, and `ieee80211w=2` makes PMF required, as required by WPA3 ([[WPA3-Deployment]]).

### Example 3: Enterprise authenticator with RADIUS

```ini
# /etc/hostapd/hostapd.conf - 802.1X authenticator (excerpt)
interface=wlan0
driver=nl80211
ssid=Lab-Enterprise
hw_mode=g
channel=6
auth_algs=1
ieee8021x=1
wpa=2
wpa_key_mgmt=WPA-EAP
rsn_pairwise=CCMP
ieee80211w=2

auth_server_addr=10.0.0.10
auth_server_port=1812
auth_server_shared_secret=Lab-Only-Password-123
acct_server_addr=10.0.0.10
acct_server_port=1813
acct_server_shared_secret=Lab-Only-Password-123
```

`ieee8021x=1` enables the authenticator role and `wpa_key_mgmt=WPA-EAP` selects enterprise key management. The `auth_server_*` lines point to [[RADIUS-Configuration]]; the shared secret must match on the server. See [[802.1X-Deployment]] for the full exchange.

### Example 4: guest SSID with isolation and a second BSS

```ini
# Additional BSS for guests on the same radio
bss=wlan0_0
ssid=Lab-Guest
wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
wpa_passphrase=Lab-Only-Password-123
ieee80211w=1
ap_isolate=1
```

The `bss=wlan0_0` section creates a second SSID; map it to the guest VLAN as described in [[Guest-Network-Isolation]] and [[Wireless-Network-Segmentation]].

## Running and verifying hostapd

Start in the foreground with debugging to see every step:

```bash
# Stop NetworkManager on the lab adapter's interface
sudo systemctl stop NetworkManager

# Run hostapd with debug output
sudo hostapd /etc/hostapd/hostapd.conf -d
```

> [!warning]+ Access-affecting command and rollback
>
> Stopping NetworkManager and starting hostapd changes the interface's role and interrupts connections. Use a dedicated lab adapter. To roll back, press Ctrl+C to stop hostapd, then `sudo systemctl start NetworkManager` and restore the previous config file.

Illustrative successful output:

```text
# Example output (illustrative), hostapd 2.11
wlan0: interface state UNINITIALIZED->ENABLED
wlan0: AP-ENABLED
wlan0: STA aa:bb:cc:dd:ee:03 IEEE 802.11: associated
wlan0: STA aa:bb:cc:dd:ee:03 WPA: 4-Way Handshake failed - pre-shared key may be incorrect
```

`AP-ENABLED` confirms startup; `WPA: KEY_COMPLETED` confirms a client authenticated. A handshake failure points to a passphrase mismatch.

For long-running use, enable the service only after testing:

```bash
sudo systemctl enable hostapd
sudo systemctl start hostapd
```

## hostapd_cli operations

```bash
# Check the daemon is alive
hostapd_cli -i wlan0 ping

# Show active configuration
hostapd_cli -i wlan0 get_config

# List associated stations
hostapd_cli -i wlan0 all_sta
```

`ping` returns `PONG` when the control socket works. `get_config` echoes the running settings, which is the authoritative check that a change actually took effect. `all_sta` lists each station with flags such as `AUTHORIZED`, byte counters, and signal information. Useful subcommands include `deauth_sta` (for a lab client you own), `reload`, and `disable`/`enable`; confirm the exact list with `hostapd_cli -h` for your version.

## Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| `Could not set channel` | Wrong regulatory domain or unsupported channel | `iw reg set <country>`, pick a legal channel |
| `nl80211: driver does not support AP mode` | Adapter lacks AP support | Use a compatible adapter; check `iw phy` |
| `Unknown configuration item` | Option not in this version | Compare with shipped `hostapd.conf` example |
| `WPA: 4-Way Handshake failed` | Passphrase mismatch | Verify passphrase on client and AP |
| `RADIUS: no response` | Secret, firewall, or IP wrong | Check server logs and `clients.conf` |
| Clients associate but no traffic | Bridge or DHCP problem | Check bridge, `dnsmasq`, and routing |

## Defensive use and legal limits

hostapd is used defensively to build a lab AP that demonstrates correct settings: PMF, WPA3, guest isolation, dynamic VLANs, enterprise authentication, and fast roaming. Keep power low, use a lab SSID, and never impersonate an existing network. An AP you configure is a radio transmitter subject to local regulations, so set the correct regulatory domain and legal channel. Do not use hostapd to create a deceptive clone of a network you do not own.

## Summary

hostapd is the Linux AP and 802.1X authenticator daemon configured through `hostapd.conf`. Use `iw phy` and `iw reg get` to confirm hardware and regulatory support, build configs for WPA2, WPA3-SAE, enterprise RADIUS, and guest BSS sections, then verify with `hostapd -d`, `hostapd_cli get_config`, and `all_sta`. Start on a dedicated lab adapter with a tested rollback, and confirm every setting from the running daemon rather than the file alone.

## References

- [hostapd project page](https://w1.fi/hostapd/) — Jouni Malinen, current. Accessed 2026-11-23.
- [hostapd.conf example configuration file](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostapd / Jouni Malinen, current. Accessed 2026-11-23.
- [Linux kernel nl80211 documentation](https://www.kernel.org/doc/html/latest/networking/ieee80211.html) — Linux Kernel Organization, current. Accessed 2026-11-23.
- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
