---
title: Guest Network Isolation
aliases:
  - Guest Wi-Fi Isolation
  - Guest WLAN Design
  - Visitor Network Segregation
tags:
  - wireless-security
  - defense
  - guest
  - isolation
  - vlan
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Guest Network Isolation

> [!info]+ Key idea
>
> A guest network gives visitors internet access without giving them access to internal systems. Isolation is achieved with a separate SSID, a separate VLAN, client isolation, and firewall rules that permit only the required services (DNS, DHCP, web) and block everything else.

> [!warning]+ Scope
>
> Design and test guest isolation only on equipment you own, using lab ranges such as `10.0.0.0/24` and `192.168.56.0/24`. Do not bridge a guest SSID into a production network during testing.

## Why guest networks need their own design

Visitors, contractors, and personal devices are untrusted. They may be infected, misconfigured, or simply curious. If they join the same network as staff, they gain layer-2 reachability to internal services, can perform discovery and scanning, and can consume address space and airtime. [[Wireless-Network-Segmentation]] describes the broader zoning model; this note focuses on the guest zone.

An unisolated guest network is a frequent source of real incidents: a guest laptop with file sharing, a contractor device scanning internal hosts, or a rogue device offering a [[Rogue-Access-Points|rogue AP]] from a desk port. The goal is to make the guest network a path to the internet and nothing else.

### Architecture

```mermaid
flowchart TB
    GUESTSTA["Guest clients (SSID: Lab-Guest)"]
    STAFFSTA["Staff clients (SSID: Lab-Staff)"]
    AP["AP / controller"]
    GVLAN["Guest VLAN 20 (10.0.20.0/24)"]
    SVLAN["Staff VLAN 10 (10.0.10.0/24)"]
    MGMT["Management VLAN (10.0.0.0/24)"]
    FW["Firewall / inter-VLAN policy"]
    DNS["DNS and DHCP (internal or lab)"]
    PORTAL["Captive portal (optional)"]
    INET["Internet / upstream"]

    GUESTSTA -->|"guest SSID"| AP
    STAFFSTA -->|"staff SSID"| AP
    AP -->|"guest VLAN 20"| GVLAN
    AP -->|"staff VLAN 10"| SVLAN
    AP -.->|"mgmt traffic only, never guest"| MGMT
    GVLAN --> FW
    SVLAN --> FW
    FW -->|"allow DNS/DHCP/HTTP(S) only"| DNS
    FW -->|"allow portal"| PORTAL
    FW -->|"allow outbound web"| INET
    FW -.->|"BLOCK guest to staff"| SVLAN
    FW -.->|"BLOCK guest to management"| MGMT
```

Key parts of the diagram:

- The guest SSID maps to its own VLAN and subnet. It never shares a broadcast domain with staff or management.
- The firewall is the enforcement point. It allows only the services guests need and explicitly blocks the staff and management VLANs.
- The AP's management interface lives in the management VLAN. Guests must never be able to reach it; this is a common misconfiguration.
- Client isolation ([[Wireless-Client-Isolation]]) is enabled on the guest SSID so guests cannot reach each other.

## Step-by-step design

1. Choose a dedicated SSID with a non-revealing name, for example `Lab-Guest`. Do not reuse the staff SSID with a different password; the SSID is the primary separation point for clients.
2. Assign a dedicated VLAN and subnet. In the lab use `10.0.20.0/24` (VLAN 20). The AP or controller maps the SSID to this VLAN. See [[Wireless-Network-Segmentation]].
3. Enable client isolation on the guest SSID ([[Wireless-Client-Isolation]]).
4. Provide DHCP and DNS. These can come from a firewall, a controller, or a lab server, but the server must be reachable from the guest VLAN and the guest must not reach other internal services on that server.
5. Write firewall rules with a default-deny stance: allow only DHCP (UDP 67/68), DNS (UDP/TCP 53), HTTP/HTTPS (80/443) for the captive portal and internet, and any explicitly required service. Deny all other destinations, especially the staff VLAN, management VLAN, and internal server subnets.
6. If a captive portal is required, place it in a DMZ or on the firewall itself, not on an internal server. Ensure the portal is reachable before authentication (typically via HTTP redirect and HTTPS).
7. Apply rate limiting or per-client bandwidth policies if airtime or upstream bandwidth is limited.
8. Log guest sessions and authentication events to [[Wireless-Monitoring]], with an appropriate privacy policy.

## Firewall policy example (nftables)

Assume Ubuntu 24.04 with nftables 1.0.x, guest interface `vlan20`, and lab networks as above. This is a simplified single-host example; in production the equivalent policy runs on a firewall or controller.

```bash
# Guest isolation policy - lab example
sudo nft add table inet guest_filter
sudo nft add chain inet guest_filter forward '{ type filter hook forward priority 0 ; policy drop ; }'

# Allow established and related traffic (replies to guest requests)
sudo nft add rule inet guest_filter forward ct state established,related accept

# Allow guest VLAN to reach DNS and DHCP services
sudo nft add rule inet guest_filter forward ip saddr 10.0.20.0/24 ip daddr 10.0.0.53 udp dport 53 accept
sudo nft add rule inet guest_filter forward ip saddr 10.0.20.0/24 ip daddr 10.0.0.53 tcp dport 53 accept
sudo nft add rule inet guest_filter forward ip saddr 10.0.20.0/24 udp dport 67-68 accept

# Allow guest VLAN to reach the internet on web ports only
sudo nft add rule inet guest_filter forward ip saddr 10.0.20.0/24 oif eth0 tcp dport 80 accept
sudo nft add rule inet guest_filter forward ip saddr 10.0.20.0/24 oif eth0 tcp dport 443 accept

# Explicitly deny guest access to staff and management networks
sudo nft add rule inet guest_filter forward ip saddr 10.0.20.0/24 ip daddr 10.0.10.0/24 drop
sudo nft add rule inet guest_filter forward ip saddr 10.0.20.0/24 ip daddr 10.0.0.0/24 drop
```

Explanation of each rule group:

- The `forward` chain with `policy drop` is the default-deny baseline. Anything not explicitly allowed is blocked.
- `ct state established,related accept` permits reply traffic to connections the guest initiated, so the policy remains stateful.
- The DNS and DHCP rules allow name resolution and address assignment. Replace `10.0.0.53` with your lab DNS address.
- The web rules permit outbound HTTP/HTTPS on the upstream interface (`eth0`). Adjust the interface name to your lab.
- The final two rules are explicit denies for staff and management networks. They are technically redundant under a default-drop policy, but they make the intent visible and are useful as audit markers.

View and roll back:

```bash
# View the active ruleset
sudo nft list ruleset

# Rollback: remove the entire table
sudo nft delete table inet guest_filter
```

> [!warning]+ Access-affecting change
>
> A default-drop forward policy can break all routing through the lab firewall if applied on the wrong host or interface. Build the rules on a lab firewall first, keep an out-of-band console session open, and use the `nft delete table` rollback above. Test from a guest client after each rule addition.

## AP/controller configuration

On a Linux AP using `hostapd`, a guest SSID is typically a second BSS on the same radio, mapped to a VLAN. A simplified excerpt:

```ini
# /etc/hostapd/hostapd.conf - primary SSID plus guest BSS
interface=wlan0
driver=nl80211
ssid=Lab-Staff
wpa=2
wpa_key_mgmt=WPA-EAP
ieee8021x=1
auth_server_addr=10.0.0.10
auth_server_shared_secret=Lab-Only-Password-123

# Guest BSS on the same radio
bss=wlan0_0
ssid=Lab-Guest
wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
wpa_passphrase=Lab-Only-Password-123
ieee80211w=1
ap_isolate=1
```

The `bss=` section creates a second basic service set with its own SSID and security settings. In a production controller, the equivalent is a separate WLAN profile mapped to VLAN 20. Confirm that the AP actually tags guest traffic with VLAN 20 (for example with `bridge vlan show` or the controller's client detail view); an SSID without the correct VLAN tag defeats the design.

## Verification checklist

| Test | Method | Expected result |
|---|---|---|
| Guest can reach internet | `curl https://example.com` from guest client | HTTP response |
| Guest cannot reach staff | `ping 10.0.10.20` from guest client | No replies |
| Guest cannot reach AP management | `curl http://10.0.0.2` from guest client | Blocked / timeout |
| Guest cannot reach another guest | `ping` another guest client | No replies (client isolation) |
| DNS works | `dig example.com` from guest client | Answer returned |
| DHCP assigns guest subnet | `ip addr` on guest client | Address in `10.0.20.0/24` |
| Rules are active | `sudo nft list ruleset` | Guest policy present |

> [!tip]+ Test from the guest perspective
>
> Always verify from a real client associated to the guest SSID, not from the firewall. The client's VLAN tag, DHCP answers, and AP forwarding behaviour are all part of the system. A rule that looks correct on the firewall can be bypassed by a mis-tagged SSID.

## Trade-offs and common mistakes

| Choice | Security benefit | Cost or limitation |
|---|---|---|
| Separate SSID | Clear client separation, easy policy | Extra beacon overhead; too many SSIDs hurt airtime |
| Separate VLAN and subnet | Strong layer-3 boundary | Requires VLAN-capable infrastructure |
| Client isolation | Blocks guest-to-guest | Breaks peer-to-peer guest applications |
| Captive portal | Logs and terms of use | Extra failure point; compatibility issues |
| Default-deny firewall | Least privilege | More rules to maintain; mistakes can break DNS |

Common mistakes:

- Reusing the staff passphrase on the guest SSID, which lets staff credentials onto guest and blurs the boundary.
- Forgetting client isolation, leaving guests visible to each other.
- Allowing the guest VLAN to reach the DHCP/DNS server's other services, turning one allowed port into a path to internal applications.
- Placing the AP's management interface in the guest VLAN.
- Leaving guest access to RFC1918 private ranges open "for convenience", which re-opens the internal network.

## Level 5: enterprise operation

At enterprise scale, guest access is usually handled by a controller or a dedicated guest service with:

- A separate guest WLAN profile pushed to all APs, with VLAN or VXLAN overlay to a central guest gateway.
- Integration with a captive portal or sponsor-based registration, so identities are logged.
- Time-limited accounts and bandwidth quotas.
- Regulatory compliance: many jurisdictions require logging of guest internet access and a terms-of-use acceptance.
- Regular audits that attempt guest-to-internal access from the guest VLAN and verify the deny path ([[Wireless-Security-Auditing]]).

Traffic from guest networks should also be monitored for outbound threats ([[Wireless-Intrusion-Detection]] and the broader network monitoring material), because guests can be infected and can attack the internet from your connection.

## Summary

Guest network isolation is a layered design: a dedicated SSID, a dedicated VLAN and subnet, client isolation on the AP, a default-deny firewall that allows only necessary services, and a portal or logging layer if required. Verify from an actual guest client that internal networks and AP management are unreachable, and keep rollback commands ready before applying default-deny rules. Combine with [[Wireless-Network-Segmentation]] and [[Wireless-Client-Isolation]] for a complete result.

## References

- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [hostapd.conf example configuration file](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostapd / Jouni Malinen, current. Accessed 2026-11-23.
- [nftables documentation](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page) — nftables project, current. Accessed 2026-11-23.
- [Cisco Guest Access WLAN design guide](https://www.cisco.com/c/en/us/support/wireless/wireless-lan-controller-software/products-installation-and-configuration-guides-list.html) — Cisco, current. Accessed 2026-11-23.
