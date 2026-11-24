---
title: Managed Mode
aliases:
  - WiFi Managed Mode
  - Station Mode
tags:
  - wireless
  - aircrack-ng
  - interface-mode
  - tool
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Managed Mode

> [!info]+ Key idea
>
> Managed mode is the normal operating mode of a wireless client, where the interface associates with an access point and carries user traffic. It is the mode restored after a monitor-mode lab, and the mode in which ordinary connectivity is tested.

## 1. Fundamentals: what managed mode does

Managed mode, often called station mode, is the default mode of a wireless interface and the mode in which an ordinary laptop or phone operates when it joins a WiFi network. In this mode the device behaves as a client: it scans for networks, associates with an access point, authenticates, and sends user traffic. The interface presents a normal network device to the operating system, which can obtain an address through DHCP and use applications as usual, exactly as if the connection were wired. This is the mode used for everyday connectivity and is described in [[Wireless-Networking]] and [[Access-Points-Linux]].

Managed mode filters frames. The driver and mac80211 discard frames not addressed to this station, handle management frames internally, and pass only relevant data to the network stack, as described in [[IEEE-802.11-Linux]]. This is why a normal application cannot see beacons or handshakes, and why monitor mode is needed for capture, as described in [[Monitor-Mode]]. The filtering is a normal part of the driver's job and is not a security feature that an auditor can rely on. The two modes serve different purposes and are not interchangeable, so a clear idea of which mode an interface is in at each stage of a lab prevents many confusing errors.

In an Aircrack-ng workflow, managed mode is the starting and ending state, because the interface is switched away from it for capture and then restored so the machine returns to normal operation. Before a lab the interface may be in managed mode; it is switched to monitor mode for capture and restored afterwards. A client used to generate a handshake must be in managed mode to associate, as described in [[Handshake-Concepts]]. Verification that the client is connected uses `iw dev wlan0 link`, as described in [[BSSID-and-Client-Analysis]].

> [!warning]+ Authorized lab only
>
> Associate clients only with access points you own. Use dummy credentials and keep lab signals contained with low transmit power so that no third-party device sees or joins your lab network.

## 2. History and purpose

Managed mode was the original operating mode of 802.11 stations, and the standard's security architecture was built around the idea of a station that associates with an access point and establishes a protected relationship with it. The standard defines a station as a device that associates with an access point in infrastructure mode, and the whole security model of WPA and WPA2 assumes this relationship. Monitor mode was added as a special mode for analysis, but the everyday mode remains managed. Understanding managed mode is therefore understanding how a normal client behaves, which is the baseline against which an auditor compares unusual frames and identifies behaviour that does not fit a legitimate association.

The purpose of filtering in managed mode is efficiency and normal operation, since processing every frame on a busy channel would waste battery and CPU on traffic the device does not need. A device does not need to process every frame on the channel, so the driver discards most of them. For security, this means a compromised host cannot casually observe the air without changing the interface mode, which usually requires root privileges. This is a small barrier, not a security control, because an authorized user can switch modes. See [[Monitor-Mode]].

## 3. Technical internals: association and frame handling

In managed mode, the interface follows the state machine described in [[IEEE-802.11-Linux]]. It scans by listening for beacons or sending probe requests, authenticates, associates, and then completes the security handshake. Once the handshake succeeds, the controlled port is authorized and data frames can flow, as described in [[Management-Frames]] and [[Four-Way-Handshake]], which is why a capture shows EAPOL frames before encrypted user traffic.

Frames received in managed mode are processed by the driver and the shared mac80211 implementation before any application sees them. Those addressed to the station are decrypted and passed to the network stack; others are discarded. Management frames such as beacons are used internally for timing and roaming but are not delivered to ordinary applications. This is the key contrast with monitor mode, where all frames are delivered with radiotap metadata, as described in [[Packet-Capture-Wireless]].

```mermaid
flowchart TD
    SCAN["Scan for beacons"] --> AUTH["Authenticate"]
    AUTH --> ASSOC["Associate"]
    ASSOC --> HS["Four-way handshake"]
    HS --> DATA["Encrypted data frames"]
    DATA --> STACK["Normal network stack"]
```

The diagram shows the path a managed client follows. Each step must succeed before the next, which is why reading a capture in this order is useful. A client that stops at authentication has a configuration problem; a client that reaches data frames has completed the handshake.

### 3.1 Security state in managed mode

The interface reports its security state through `iw dev wlan0 link`, which shows the connected BSSID, signal strength, and security suite without requiring a packet capture. This is the command to verify that a client is on the expected network and using the expected cipher, as described in [[Wireless-Encryption-Linux]]. It is also how you confirm that a client did not associate with an evil twin, as described in [[Evil-Twin-Linux]].

### 3.2 Power management

Managed clients may sleep to save battery, entering a power-save state in which the access point buffers their frames and the client wakes periodically to check for them. The access point buffers frames and advertises them in a Traffic Indication Map, and the client wakes to request them with a Power Save Poll, as described in [[Control-Frames]]. This behaviour affects a capture: a sleeping client does not send frames during its sleep period, which can look like inactivity. In a lab, keep clients awake during a capture to avoid confusing power management with a missing handshake.

## 4. Practical: using and verifying managed mode

The following commands manage and verify a managed-mode interface. They assume an interface named wlan0 and a lab access point you own.

```bash
# Confirm the interface is in managed mode
iw dev wlan0 info

# Bring the interface up if it is down
sudo ip link set wlan0 up

# Scan for lab networks
sudo iw dev wlan0 scan | grep -E 'SSID|BSSID|signal'

# Associate using wpa_supplicant with a lab configuration
sudo wpa_supplicant -i wlan0 -c /path/to/lab.conf

# Verify the resulting association
iw dev wlan0 link
```

The first command should report `type managed`. The scan lists nearby networks, and the wpa_supplicant command associates using a configuration file that must contain the dummy credentials for your lab. The final command confirms the BSSID and security suite. If the link command reports no association, check the configuration file and the access point settings. The exact configuration syntax is documented in the wpa_supplicant project files.

```bash
# Obtain an address from the lab DHCP server
sudo dhclient wlan0

# Confirm connectivity within the lab network
ping -c 3 192.168.56.1
```

These commands apply only to the isolated lab network and will not work on a network you do not control. The address shown is an example from a private range and must be replaced with your own lab gateway. Record the observed output rather than inventing it.

After a monitor-mode exercise, restore managed mode using airmon-ng:

```bash
# Stop the monitor interface
sudo airmon-ng stop wlan0mon

# Verify the interface is back in managed mode
iw dev wlan0 info
```

The verification step is essential because airmon-ng may leave the interface renamed or down, and only `iw dev` confirms the actual state. An interface left in monitor mode cannot connect to a normal network, which is a common sign of an unfinished lab. See [[Airmon-ng]] and [[Monitor-Mode-Problems]] for the restoration procedure.

> [!tip]+ Use two adapters when possible
>
> A dedicated adapter for the managed client and another for monitor capture avoids mode switching and makes the handshake sequence easier to observe. Each adapter should be confirmed with `iw list` first.

## 5. Security analysis: managed mode as the baseline

Managed mode is the state an attacker wants a client to be in when associating to an evil twin, as described in [[Evil-Twin-Linux]]. The client's behaviour in managed mode is normal, so detecting a malicious association requires checking the BSSID and security suite rather than the mode. A client that reports an unexpected BSSID has connected to another radio, which may be a neighbour or an attacker. The verification command is part of both lab work and incident response.

Managed mode also limits visibility. A user who wants to inspect the air must change modes, which requires privileges. This is a practical barrier, not a defense, because an attacker with local access can do the same. The security of the network must therefore come from cryptographic controls, as described in [[Wireless-Defense-Linux]].

Client configuration matters more than the mode in which the client operates, because a secure protocol can still be undermined by a supplicant that accepts the wrong network. A client that does not validate the server certificate in enterprise mode is vulnerable even though it is in a correct managed mode, as described in [[Wireless-Authentication-Linux]]. The mode describes how the interface operates, not how securely it authenticates. Keeping these ideas separate prevents confusion in analysis.

## 6. Advanced: virtual interfaces and mode coexistence

Some drivers allow a managed and a monitor interface to coexist on one radio, as described in [[Monitor-Mode]]. This is useful because a client can remain associated while a second interface captures. The limitation is that both interfaces share the radio's channel, so the capture follows the client when it roams. A dedicated capture adapter avoids this, as described in [[Capture-Quality]].

Mode changes can disrupt other network services, including a DHCP lease and any application that relies on the interface, which is another reason to use a dedicated adapter for lab work. A DHCP client or network manager may react when the interface goes down, which is why airmon-ng can stop conflicting processes, as described in [[Airmon-ng]]. In a lab this is acceptable; on a machine you rely on for other work it is not. Use a dedicated adapter and restore services after the lab.

For automation, a script can verify that a client is associated with the expected BSSID before starting a capture. It should parse the output of `iw dev wlan0 link`, validate that a BSSID is present, and compare it with the expected value. Treat the output as untrusted and handle the case where no association exists. This guard prevents a capture from proceeding while the client is disconnected.

## 7. Verifying the client before a capture

A handshake can only be captured if a managed client actually associates with the lab access point. Before starting airodump-ng, verify the client's state with `iw dev wlan0 link`. The command should report the access point's BSSID, a received signal strength, and a security suite such as WPA2 with CCMP. If it reports "Not connected," no handshake will be produced, and a deauthentication would have nothing to trigger. This simple check prevents a large share of failed lab sessions.

Record the client's MAC address as well, which is shown as the device's address in `iw dev`. Airodump-ng lists associated clients by MAC address, and a deauthentication command needs that address to target one client, as described in [[Aireplay-ng]]. Keeping a short table of the lab's BSSID, channel, client MAC, and security suite before starting makes every later command easier to interpret and reduces the chance of typing an address from the wrong network.

If the client cannot associate, work through the likely causes in order: the access point may not be configured as expected, the wpa_supplicant configuration may contain a wrong dummy key, the regulatory domain may block the channel, or the driver may be in the wrong mode. Check each with a specific command rather than guessing. The troubleshooting sequence is covered in [[Troubleshooting-Aircrack]] and [[Monitor-Mode-Problems]]. Once association succeeds, record the observed output as evidence.

## 8. Managed mode and network identity

A managed client decides which network to join, and that decision is where identity matters. A client that selects a network by name alone can be tricked into associating with an evil twin, as described in [[Evil-Twin-Linux]]. In an enterprise, the client's configuration should require a specific server certificate so that a managed association occurs only with the genuine network, as described in [[802.1X-Linux]]. The mode itself does not enforce this; it is the supplicant configuration running in managed mode that does.

The implication for an auditor is that `iw dev wlan0 link` is a security check, not merely a connectivity check. It reports the BSSID the client actually chose, which can be compared with the expected value from the lab inventory. A mismatch is a finding worth investigating, even if the network name is correct. This habit of verifying the address rather than the name is a recurring theme in wireless security and is described in [[BSSID]].

After a lab, a client in managed mode may reconnect automatically to a previously used lab network when it is nearby. This is normal behaviour but can interfere with later exercises. Document the client's saved network list and remove test entries during cleanup so that each lab starts from a known state. Keep this practice in the lab as a habit that transfers to professional work.

## 9. Common mistakes

A common mistake is trying to capture frames from a managed-mode interface and concluding the tool is broken. The interface filters exactly the frames you want, so monitor mode is required.

Another mistake is forgetting to restore managed mode after a lab. Verify with `iw dev wlan0 info` before finishing.

A third mistake is leaving a client in power-save mode during a handshake capture. Keep the client active so all frames are transmitted and the exchange is not split across sleep periods.

A fourth mistake is assuming that a successful association proves the network is legitimate. A managed client can associate with an evil twin just as easily as with the real access point if the name matches and no certificate check is enforced.

## References

- Linux Kernel Documentation, "cfg80211 - wireless configuration API" — Linux Kernel Organization, current. https://www.kernel.org/doc/html/latest/networking/cfg80211.html. Accessed 2026-11-25.
- `iw(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/iw.8.html. Accessed 2026-11-25.
- `ip(8)` man page — Linux man-pages project, current. https://man7.org/linux/man-pages/man8/ip.8.html. Accessed 2026-11-25.
- wpa_supplicant documentation, "Configuration file" — hostapd and wpa_supplicant project, 2.x. https://w1.fi/cgit/hostap/plain/wpa_supplicant/wpa_supplicant.conf. Accessed 2026-11-25.
- Aircrack-ng Documentation, "Airmon-ng" — Aircrack-ng project, 1.7.x. https://www.aircrack-ng.org/doku.php?id=airmon-ng. Accessed 2026-11-25.
- IEEE Standard for Information Technology, "Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE 802.11-2020. https://standards.ieee.org/ieee/802.11/6246/. Accessed 2026-11-25.
