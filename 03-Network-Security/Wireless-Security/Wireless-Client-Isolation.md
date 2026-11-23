---
title: Wireless Client Isolation
aliases:
  - AP Client Isolation
  - Wireless Peer Blocking
  - Station Isolation
tags:
  - wireless-security
  - defense
  - isolation
  - layer-2
  - guest
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Client Isolation

> [!info]+ Key idea
>
> Client isolation is an AP or controller feature that prevents associated wireless clients from sending traffic directly to each other. It turns a shared wireless network into a set of individual connections that can reach the internet or upstream network but not one another.

> [!warning]+ Scope
>
> Test only on an AP and clients you own, on an isolated lab network such as `192.168.56.0/24`. Client isolation changes connectivity, so confirm the lab devices have no production role before enabling it.

## The problem it solves

In a normal wireless network, the AP bridges all associated clients into the same layer-2 broadcast domain. If two clients are on the same SSID and VLAN, they can exchange frames through the AP as if they were plugged into the same switch. That exposes each client to others on the network: file sharing, accidental discovery services, peer-to-peer applications, and deliberate scanning or attacks between clients.

The threat is real even without malicious intent. A guest's laptop with file sharing enabled can be visible to every other guest. A compromised device can scan and attack neighbours directly at layer 2. [[Wireless-MITM]] and the general poisoning material in [[ARP-Spoofing]] describe techniques that become much harder when clients cannot reach one another.

Client isolation is a layer-2 control. It is distinct from [[Guest-Network-Isolation]], which is a broader design using separate SSIDs, VLANs, and firewall policy, and from [[Wireless-Network-Segmentation]], which organises the whole network into zones. Client isolation is one tool inside those larger designs.

## How client isolation works

At an AP, frames from a wireless client arrive at the AP's bridge. Normally the AP forwards a frame from client A to client B if B is associated and the destination MAC matches. With client isolation enabled, the AP drops frames whose destination is another wireless client on the same AP (and, depending on implementation, clients on other APs in the same controller domain). Traffic to the wired network, the default gateway, and the internet is still forwarded.

```mermaid
flowchart LR
    A["Client A (192.168.56.11)"]
    B["Client B (192.168.56.12)"]
    AP["AP with client isolation enabled"]
    UP["Uplink to gateway / internet"]
    A -->|"Frame to Client B"| AP
    AP -.->|"DROPPED by isolation"| B
    A -->|"Frame to gateway"| AP
    AP -->|"Forwarded"| UP
    B -->|"Frame to gateway"| AP
    AP -->|"Forwarded"| UP
```

The dotted line is the important one: same-SSID peer traffic is blocked at the AP, while upstream traffic continues. Some systems implement this with a per-client private VLAN or by marking the client's bridge port so it cannot forward to other wireless ports. On Linux `hostapd`, the setting is `ap_isolate=1`.

> [!note+] What isolation does not do
>
> Client isolation does not encrypt traffic (that is the job of WPA2 or WPA3), does not authenticate clients, does not block traffic from the AP to a client, and does not stop a client from reaching servers on the wired network unless segmentation and firewall policy also apply. It is a focused peer-blocking control, not a complete security boundary.

## Configuration examples

### Linux hostapd

Add one line to the AP configuration described in [[Secure-Access-Point-Configuration]]:

```ini
# /etc/hostapd/hostapd.conf - excerpt
interface=wlan0
ssid=Lab-Guest
wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
wpa_passphrase=Lab-Only-Password-123
ieee80211w=1
ap_isolate=1
```

`ap_isolate=1` tells `hostapd` to block forwarding between associated stations. Apply the change by restarting the AP service:

```bash
sudo systemctl restart hostapd
```

Some drivers require bridge-level isolation as well. If the AP bridges `wlan0` to `br0`, check the bridge and, on systems that expose it, enable the corresponding bridge port isolation. Consult the driver documentation for the exact option, because this is hardware dependent.

### Controller-based APs

Most enterprise controllers expose a per-WLAN setting with a name such as "client isolation", "peer blocking", or "AP isolation". The procedure is generally:

1. Select the guest or hotspot WLAN (the policy profile).
2. Enable client/peer isolation for that WLAN.
3. Apply the change and confirm the running configuration.
4. Test with two clients.

Vendor command syntax varies, so use the vendor's configuration guide rather than copying an unverified command. The concept is identical: the AP drops client-to-client frames.

## Verification: proving isolation works

Use two lab clients on the same SSID and a third host on the wired network.

1. Before enabling isolation, confirm clients can reach each other:

```bash
# On Client A (192.168.56.11), ping Client B
ping -c 3 192.168.56.12
```

Expected before: replies arrive. Expected after: 100% packet loss or "Destination Host Unreachable".

2. Confirm clients still reach the gateway and internet:

```bash
# On Client A
ping -c 3 192.168.56.1
curl -sS -o /dev/null -w "%{http_code}\n" https://example.com
```

Expected after isolation: gateway replies and the HTTP status code is returned. If this fails, isolation was configured too broadly (for example blocking all forwarding, not just peer forwarding).

3. On the AP, confirm the live setting:

```bash
hostapd_cli -i wlan0 get_config | grep -i isolate
```

4. Optional: capture with [[Wireshark-for-Wireless]] on a monitor-mode adapter and observe that frames from Client A addressed to Client B are not retransmitted by the AP. This is evidence at the packet level and is the kind of proof used in [[Wireless-Security-Auditing]].

> [!warning]+ Test impact
>
> Enabling isolation interrupts peer-to-peer services such as casting, printing to a shared device, and local file sharing. Warn lab users, and keep a maintenance window if this is applied to a production WLAN. Rollback is to disable the setting and restart the AP or apply the controller policy.

## Trade-offs and limitations

| Aspect | Effect of client isolation |
|---|---|
| Security | Blocks direct client-to-client attacks and discovery |
| User experience | Breaks peer-to-peer apps, casting, some printers, local discovery |
| Performance | No significant cost; can reduce broadcast noise |
| Compatibility | Some devices rely on peer discovery and appear "broken" |
| Scope | Per SSID or per WLAN; must be enabled everywhere it is needed |

Important limitations:

- Isolation on one AP does not necessarily block client-to-client traffic across different APs. Controller-based systems often apply it globally within a WLAN, but verify with a two-AP lab.
- IPv6 neighbour discovery and multicast may be handled differently. Test IPv6 explicitly if your network uses it; some implementations block unicast but still allow multicast discovery.
- A client can still attack the gateway or any server on the wired network. Combine with [[Guest-Network-Isolation]] and inter-VLAN firewall rules.
- Captive portals and local web services need the client to reach the portal server, which is usually on the wired side. Ensure the portal is reachable even with isolation on.

## Failure scenarios

- **Isolation enabled on the wrong WLAN.** Staff devices lose access to shared printers and collaboration tools. Mitigation: change one WLAN at a time and verify the label before applying.
- **Isolation appears not to work.** Some APs allow "uplink" or "gateway" exceptions, and some client pairs communicate over a direct Wi-Fi Direct or peer-to-peer link that never passes through the AP. Such traffic is outside the AP's control; use client policy to disable it.
- **Driver does not honour the setting.** Confirm with a packet capture and the AP logs rather than trusting the checkbox. [[Wireless-Security-Auditing]] treats observed behaviour as the only valid evidence.

## Level 5: enterprise considerations

At scale, client isolation is a policy profile attribute, not a per-device setting. Enterprise practice:

- Define separate WLAN profiles for staff, guest, and IoT, with isolation enabled for guest and IoT and disabled for staff unless a need is proven.
- Audit policy profiles regularly for drift; a guest WLAN accidentally configured without isolation is a common finding.
- Correlate isolation policy with RADIUS VLAN assignment ([[RADIUS-Configuration]]) so role and controls stay aligned.
- Include isolation checks in the wireless audit checklist ([[Wireless-Security-Auditing]]) and in monitoring for configuration changes ([[Wireless-Monitoring]]).

## Summary

Client isolation is a focused layer-2 control that stops wireless clients from talking directly to each other while preserving access to the upstream network. Configure it on guest and IoT WLANs with `ap_isolate=1` on `hostapd` or the equivalent controller setting, and verify with ping tests plus a capture of your own AP. It breaks peer-to-peer services, does not replace segmentation or encryption, and must be combined with [[Guest-Network-Isolation]] and [[Wireless-Network-Segmentation]] for a complete design.

## References

- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [hostapd.conf example configuration file](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostapd / Jouni Malinen, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [Cisco Wireless LAN Controller configuration documentation](https://www.cisco.com/c/en/us/support/wireless/wireless-lan-controller-software/products-installation-and-configuration-guides-list.html) — Cisco, current. Accessed 2026-11-23.
- [Linux bridge documentation](https://www.kernel.org/doc/Documentation/networking/bridge.txt) — Linux Kernel Organization, current. Accessed 2026-11-23.
