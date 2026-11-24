---
title: Access Points on Linux
aliases:
  - Access Point Linux
  - Linux Access Point
tags:
  - wireless
  - access-point
  - hostapd
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Access Points on Linux

> [!info]+ Key idea
>
> An access point bridges wireless clients to a wired network and is the natural focus of both wireless defense and an owned-lab audit. Linux can act as an access point using hostapd, which makes it possible to build a controllable lab network.

## 1. Fundamentals: the access point's job

An access point, often shortened to AP, is the device that wireless clients connect to in infrastructure mode. It has two roles. It broadcasts a network name so clients can find it, and it bridges wireless frames onto a wired network, such as the Ethernet link to a router or the internet. In a home, the access point is usually built into the router. In an enterprise, dedicated access points are managed centrally.

The access point is also the point where security is enforced. It decides which clients may associate, which security suite is used, and how keys are exchanged. For that reason, understanding access points is essential to both defending a network and auditing one you own. The frame types an access point sends are described in [[Management-Frames]], and its unique address is explained in [[BSSID]].

A Linux machine can be configured as an access point. This is useful for labs because it gives you full control over settings such as the channel, the network name, and the security suite. The usual tool is hostapd, a userspace daemon that puts a wireless interface into access point mode and handles authentication and association. The network side is provided by a bridge and a DHCP server. This arrangement is the basis of many small labs and of embedded systems such as Raspberry Pi access points.

It helps to distinguish infrastructure mode from two alternatives. In ad hoc mode, stations communicate directly without an access point; there is no central bridge and no BSSID in the same sense. In mesh mode, access points relay traffic for one another over wireless links, which is useful for covering large areas without a cable to every device. Most security guidance, including the Aircrack-ng workflows in this series, assumes infrastructure mode. Mesh networks add their own security considerations because a compromised mesh node can affect many hops, and those are outside the scope of this note.

> [!warning]+ Authorized lab only
>
> Operate an access point only for a lab you own, on an isolated network and with low transmit power. Do not broadcast a name that impersonates a third-party network, and do not bridge your lab to a network you do not control.

## 2. How an access point works

Access point operation follows a predictable sequence. First the device creates a basic service set, identified by its BSSID, which is normally the MAC address of its wireless interface. It begins sending beacon frames at a regular interval, advertising the network name, channel, supported rates, and security capabilities. The beacon contents come from information elements, described in [[Wireless-Frames]].

When a client sends a probe request or an authentication request, the access point replies. After association, the access point assigns an association identifier and, if security is enabled, runs the four-way handshake with the client. The handshake derives the keys that protect subsequent data frames, as described in [[Four-Way-Handshake]]. Finally, the access point bridges encrypted data frames between the wireless client and the wired network, decrypting on the wireless side and re-encapsulating into Ethernet frames on the wired side.

The bridging step matters for security. The access point is the boundary where the 802.11 header is removed and an Ethernet header is built. Addresses at layer two therefore change at the access point, while IP addresses remain the same. This is why a wireless capture and a wired capture of the same conversation show different MAC addresses but the same IP endpoints.

Multiple access points can share one network name to form an extended service set. They are connected by a distribution system, usually a wired network, and allow clients to roam between them. Each still has its own BSSID. Roaming works through reassociation, described in [[Management-Frames]]. Consistent security settings across all access points are important, because a client that roams to a weaker one can be exposed.

## 3. Technical internals: hostapd and the Linux AP stack

Linux builds an access point from several pieces. The kernel wireless subsystem provides the interface in access point mode. Hostapd handles the management frames, the authentication state machine, and the key exchange. A bridge connects the wireless interface to a wired interface. A DHCP server assigns addresses to clients. Optional firewall rules control which clients can reach which networks.

```mermaid
flowchart TD
    CLIENT["Wireless client"] --> WLAN["wlan0 in AP mode"]
    WLAN --> HOSTAPD["hostapd handles management and keys"]
    WLAN --> BRIDGE["Network bridge br0"]
    BRIDGE --> ETH["Wired interface eth0"]
    BRIDGE --> DHCP["DHCP server for client addresses"]
    BRIDGE --> FW["Firewall rules for isolation"]
```

The diagram shows the parts of a Linux access point. Hostapd does not forward user traffic; it handles control. Actual frames pass through the kernel bridge. This separation explains why a misconfigured bridge can produce an access point that accepts clients but cannot reach the network.

The hostapd configuration file controls the network name, channel, security suite, and password. The security settings map directly to the RSN information element in beacons. A simplified lab example is shown below. It uses WPA2 with a pre-shared key and a private address range.

```ini
# /etc/hostapd/hostapd.conf - lab access point only
interface=wlan0
bridge=br0
driver=nl80211
ssid=LabAP
hw_mode=g
channel=6
wmm_enabled=1
auth_algs=1
wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
wpa_passphrase=LabOnlyDummyPass
```

Each option has a specific meaning. `interface` names the wireless device. `bridge` attaches it to a network bridge. `driver=nl80211` selects the modern Linux configuration interface. `ssid` sets the network name. `hw_mode=g` selects the 2.4 GHz band with 802.11g rates, and `channel` selects channel 6. `wmm_enabled=1` enables quality-of-service features. `wpa=2` selects WPA2, `wpa_key_mgmt=WPA-PSK` selects a pre-shared key, and `rsn_pairwise=CCMP` selects AES-based encryption. `wpa_passphrase` is a dummy value for the lab only; never use a real password.

> [!note]+ Driver and hardware limits
>
> Not every wireless adapter can operate in access point mode. Check `iw list` for the `AP` mode and confirm the driver supports it. A common lab adapter based on a chipset with a well-supported Linux driver is preferable to a consumer USB device with no AP support. See [[Driver-Compatibility]].

## 4. Practical: building a lab access point

The following steps outline an isolated lab access point on Ubuntu 24.04. They assume a second wireless interface dedicated to the lab and a wired interface already connected to an isolated network. Snapshot the VM first.

```bash
# Install the required packages
sudo apt update
sudo apt install -y hostapd bridge-utils isc-dhcp-server

# Stop the service until the configuration is ready
sudo systemctl stop hostapd
```

Create a bridge by editing the netplan configuration. The exact file name varies, so inspect `/etc/netplan/` first. The example below assigns a static address to the bridge and attaches both interfaces.

```yaml
network:
  version: 2
  renderer: networkd
  bridges:
    br0:
      interfaces: [eth1, wlan0]
      addresses: [192.168.56.1/24]
```

Apply with `sudo netplan apply`. Then configure a DHCP server to hand out addresses in the same range and start hostapd with the configuration above. Verify the result with these commands:

```bash
# Show whether the interface is in AP mode
iw dev wlan0 info

# Show connected clients and their signal strength
sudo iw dev wlan0 station dump

# Show the bridge state
bridge link show
```

The `iw dev wlan0 info` command should report `type AP`. The station dump lists associated clients with their MAC addresses and signal levels. The bridge command shows which interfaces are attached and their current state. If clients associate but get no address, check the DHCP server. If they get an address but cannot reach the network, check the bridge and firewall rules.

Expected output depends entirely on your hardware and is therefore not reproduced here. Illustrative output must always be labelled; this note does not invent observed values. Common errors include "Device or resource busy" when a network manager still controls the interface, and "nl80211: Could not configure driver mode" when the driver lacks AP support.

> [!tip]+ Keep the lab isolated
>
> Bridge the lab only to an internal or host-only network such as 192.168.56.0/24. Do not bridge it to a network with internet access unless you have deliberately configured firewall rules, and keep transmit power low so the signal does not reach third parties.

## 5. Security analysis: hardening the access point

A lab access point is also a place to practise defense. The demonstrated weaknesses in this series include handshake capture, deauthentication, and evil twin attacks. Each has a corresponding mitigation that can be configured on an owned access point.

To resist handshake capture attacks, use a long, random pre-shared key so that wordlist-based recovery is impractical, or move to WPA3 with SAE, described in [[WPA3-Linux]] and [[SAE]]. To resist deauthentication, enable management frame protection where the hardware supports it, discussed in [[Wireless-Defense-Linux]]. To resist evil twins, use an enterprise authentication scheme with server certificate validation, described in [[802.1X-Linux]], so clients can prove they are talking to the real network. Change default credentials, disable WPS, keep firmware updated, and disable legacy protocols such as WEP and TKIP. These steps are collected in [[Wireless-Defense-Linux]].

The access point also creates attack surface on its wired side. Hostapd and the DHCP server are userspace programs with their own vulnerabilities, so keep them updated and restrict management access to a dedicated interface. A lab access point should not expose a management web page to the bridged client network.

Detection on an owned access point includes watching the station list for unexpected clients, monitoring association and deauthentication rates, and checking the regulatory settings for channels you did not configure. The tools and methods are in [[Wireless-Monitoring]].

## 6. Advanced: enterprise access points and controller management

Enterprise access points differ from a single home device. They are usually thin, meaning they delegate authentication and configuration to a central controller. The radio still runs on the access point, but policy decisions come from the controller. This allows consistent settings across many devices, which is important for roaming and for security.

The authentication path in an enterprise network typically uses 802.1X with a RADIUS server, described in [[802.1X-Linux]] and [[RADIUS-Linux]]. The access point acts as an authenticator, forwarding authentication messages between the client and the server without knowing the client's credentials. This removes the shared pre-shared key, which is the weak point of WPA2-Personal. It also allows per-user credentials and revocation.

For a lab that wants to explore this, hostapd can be configured with an external RADIUS server. The setup is more involved than a pre-shared key lab but is valuable because it demonstrates why enterprise authentication resists the password-recovery workflow that Aircrack-ng performs against WPA2-Personal. Keep all credentials as dummy values and never connect a real identity provider to the lab.

Performance considerations include channel planning and transmit power. In a multi-access-point lab, adjacent access points should use non-overlapping channels and low power to avoid co-channel interference. The channel choices are explained in [[Channels-Linux]] and [[Wireless-Channel-Selection]]. Regular site surveys confirm that the signal stays inside the intended area, which is both a performance and a security control.

## 7. Physical placement and site survey

The placement of an access point is both a performance and a security decision. Radio signals weaken with distance and are attenuated by walls, so an access point placed in the centre of a space generally gives better coverage than one in a corner. Metal, concrete, and water are strong attenuators, which is why a signal can be strong in one room and almost absent in the next. For a lab, low transmit power and a small physical area are enough; for a building, a site survey measures signal levels at many points and produces a heat map.

A site survey is also a security activity. The goal is to confirm that the usable signal stops where your control ends. If a signal is strong in a public area or outside a building, a passive listener can work comfortably from there. Reducing transmit power, choosing directional antennas, and adjusting placement all reduce the footprint. In an enterprise, this is paired with wireless intrusion detection that watches for transmitters outside the expected set. The defensive program is described in [[Wireless-Defense-Linux]].

For the lab, you can perform a simple survey with a client and `iw dev wlan0 link`, which reports the received signal strength in dBm. Walk through the space and record the value at each point. Values closer to zero, such as minus thirty dBm, are strong; more negative values such as minus eighty dBm are weak. Adjust the access point until the signal is strong only inside the lab. Record the final power setting in your notes so the lab can be reproduced.

## 8. Worked lab scenario

A useful exercise is to build a lab access point, connect one client, and capture the association from a monitor-mode adapter. You will see beacons from your BSSID, a probe and authentication exchange, an association response, and four EAPOL frames. This confirms that your understanding of the sequence is correct. Next, change the pre-shared key, reconnect, and capture again. The handshake is different, which demonstrates why each session has fresh keys even with the same password. Then enable management frame protection and observe the capability in the RSN element of the beacon. Finally, attempt a deauthentication from the lab station and confirm whether the client drops; this validates the mitigation. Each step should be recorded with the command used and the observed result, and all activity must remain within your own lab.

## 9. Common mistakes

A common mistake is assuming that putting an interface into AP mode is enough. Without a bridge, DHCP, and correct firewall rules, clients may associate but have no connectivity.

Another mistake is bridging the lab to a production network. This can expose your lab to real devices and can leak lab signals beyond the intended area.

A third mistake is using a real password in the lab configuration. Always use a dummy value, because captures from the lab may be shared or analysed with tools that expose the passphrase.

## References

- hostapd documentation, "hostapd.conf configuration file" — hostapd project, 2.x. https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf. Accessed 2026-11-25.
- Linux Kernel Documentation, "mac80211: Linux IEEE 802.11 subsystem" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/mac80211.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
- Ubuntu Server Documentation, "Netplan" — Canonical, 24.04. https://documentation.ubuntu.com/server/how-to/networking/configure-networks-with-netplan/. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airmon-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airmon-ng. Accessed 2026-11-25.
