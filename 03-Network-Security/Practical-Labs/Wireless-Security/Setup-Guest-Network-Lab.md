---
title: "Lab: Set Up an Isolated Guest Network"
aliases:
  - Guest Network Lab
  - Guest Wi-Fi Isolation Lab
tags:
  - network-security
  - wireless-security
  - lab
  - segmentation
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Set Up an Isolated Guest Network

> [!info]+ Key idea
>
> A guest network gives visitors internet access without giving them a foothold on your internal systems. The whole value comes from isolation: guests must not reach your management interfaces, private servers, or each other. This lab builds and verifies that isolation on your own AP.

> [!warning]+ Strict scope — read first
>
> Use ONLY your own AP, your own router/firewall, and your own test client devices. Never connect to, probe, or reconfigure any network that is not yours. Do not expose the lab to the public internet or to a production network. All testing stays inside the private lab ranges below.

## Title

Set Up an Isolated Guest Network: SSID, VLAN, Client Isolation, and Firewall Rules

## Objective

You will create a second SSID on your own AP for guests, place it on a separate subnet, enable client isolation so guests cannot talk to each other, apply firewall rules that block guest access to private networks while allowing only necessary services (DNS, DHCP, and outbound web), and verify each restriction with tests from your own devices.

## Difficulty

Intermediate. You should understand VLANs (`[[VLAN-Fundamentals]]` in `01-Networking-Fundamentals/`), subnetting, and basic firewall rules.

## Learning Outcomes

After completing this lab you will be able to:

- Explain why a guest network must be separated from the internal LAN at Layer 2 and Layer 3.
- Configure a second SSID mapped to a separate VLAN and subnet.
- Enable wireless client isolation and explain what it blocks.
- Write firewall rules that permit DNS/DHCP/web but deny access to private RFC1918 ranges and management interfaces.
- Verify isolation withPing, TCP connection checks, and packet captures.
- Explain the risk of guest networks that are not isolated.

## Prerequisites

- [[Configure-Secure-Access-Point]] completed, so the main SSID is already hardened.
- An AP that supports multiple SSIDs and VLAN tagging, or a separate SSID-to-subnet mapping.
- A router/firewall you control (a Linux VM with `nftables` or a pfSense CE VM) to enforceguest rules.
- Understanding of [[Guest-Network-Isolation]] and [[Wireless-Network-Segmentation]].

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| AP administration interface | Create guest SSID and VLAN mapping | vendor firmware |
| Linux router/firewall VM | Enforce guest rules | Ubuntu 24.04, nftables 1.0.x |
| `nft` | Configure firewall rules | 1.0.x |
| `ping`, `nc`, `curl` | Test allowed and blocked traffic | standard |
| `tcpdump` | Capture verification traffic | 4.99x |

## Lab Environment

- One AP you own with two SSIDs: `Lab-Secure` (internal, 192.168.56.0/24) and `Lab-Guest` (guest, 192.168.56.0/24 is already used, so guests use 10.0.0.0/24).
- One Linux router/firewall VM with two interfaces: one toward the AP (trunk carrying both VLANs) and one test upstream. Assume `nftables` 1.0.x.
- One internal test client on 192.168.56.101, one guest test client on 10.0.0.101, all owned by you.
- The lab is completely isolated from production and the public internet. "Internet" in this lab means a simulated upstream on 172.16.0.0/16, not the real internet.

## Network Topology

```mermaid
flowchart TB
    subgraph CLIENTS["Wireless clients (your own)"]
        INT["Internal client<br/>192.168.56.101<br/>SSID Lab-Secure"]
        GUEST["Guest client<br/>10.0.0.101<br/>SSID Lab-Guest"]
    end
    AP["Your AP<br/>two SSIDs, VLAN 10 internal / VLAN 20 guest"]
    FW["Your Linux firewall<br/>VLAN subinterfaces<br/>enp0s1.10: 192.168.56.1<br/>enp0s1.20: 10.0.0.1"]
    UP["Simulated upstream<br/>172.16.0.1"]
    INT --> AP
    GUEST --> AP
    AP -->|"802.1Q trunk"| FW
    FW --> UP
```

The AP tags internal traffic with VLAN 10 and guest traffic with VLAN 20 on a single trunk to the firewall. The firewall owns each subnet's gateway (192.168.56.1 and 10.0.0.1) and is the only path between them, which is where isolation is enforced. Guest traffic may go to the simulated upstream but not to the internal subnet or firewall management.

## IP Addressing Plan

| Network / VLAN | Subnet | Gateway | DHCP range | Purpose |
|---|---|---|---|---|
| VLAN 10 — internal | 192.168.56.0/24 | 192.168.56.1 | 192.168.56.100–150 | Your trusted devices |
| VLAN 20 — guest | 10.0.0.0/24 | 10.0.0.1 | 10.0.0.100–150 | Visitors, isolated |
| Upstream (simulated) | 172.16.0.0/16 | 172.16.0.1 | static | Stands in for internet |
| Firewall management | 192.168.56.1 | — | — | Reachable from internal only |

Only private RFC1918 ranges appear. Guest subnet 10.0.0.0/24 is deliberately different from internal 192.168.56.0/24 so a firewall rule can distinguish them.

## Safety Requirements

> [!warning]+ Isolate the lab and restrict management
>
> Do not bridge the guest SSID to a real network or the public internet. Keep the upstream simulated. Restrict firewall and AP management to the internal VLAN; a guest must never reach a management IP.

- Configure only your own equipment. Never probe or attack any third-party network.
- Set the regulatory domain and a legal channel for the AP before enabling radios; see [[Identify-Wireless-Channels-Lab]].
- Take a backup of the AP and firewall configuration before changes for rollback.
- Client isolation and firewall rules can disrupt connectivity; apply them to the lab only and know how to remove them (see Cleanup).
- Use the dummy credential `labuser` / `Lab-Only-Password-123` for any test logins. Do not use real credentials.

## Initial Configuration

1. Back up AP and firewall configurations. Confirm the internal SSID `Lab-Secure` still works and the internal client has 192.168.56.101.

2. On the firewall VM, create VLAN subinterfaces on the trunk. Assume the physical trunk interface is `enp0s1`:

```bash
sudo ip link add link enp0s1 name enp0s1.10 type vlan id 10
sudo ip link add link enp0s1 name enp0s1.20 type vlan id 20
sudo ip link set enp0s1.10 up
sudo ip link set enp0s1.20 up
sudo ip addr add 192.168.56.1/24 dev enp0s1.10
sudo ip addr add 10.0.0.1/24 dev enp0s1.20
```

Purpose: create 802.1Q subinterfaces for VLAN 10 and 20 and assign gateway addresses. Flags: `link enp0s1` specifies the parent interface; `type vlan id N` creates the tagged subinterface; `ip addr add` assigns an address. Privileges: root. Expected output: none; verify with `ip -br addr show` listing both subinterfaces with their IPs. Errors: `RTNETLINK answers: File exists` means the subinterface already exists; remove with `ip link del` and recreate.

## Step-by-Step Procedure

1. Create the guest SSID on your AP. Set SSID `Lab-Guest`, security WPA2-Personal or WPA3-Personal with a distinct passphrase, map it to VLAN 20, and enable "client isolation" / "AP isolation" for that SSID. Client isolation blocks wireless guests from communicating with each other at Layer 2.

2. On the firewall, allow only necessary guest traffic and block the rest. Replace any existing `input`/`forward` policy with a default-deny stance for the guest VLAN. Example nftables ruleset:

```nft
table inet guest_filter {
  chain forward {
    type filter hook forward priority 0; policy drop;
    # Guest VLAN (10.0.0.0/24) to upstream: allow established/related
    ct state established,related accept
    # Allow guest DNS to the firewall gateway
    ip saddr 10.0.0.0/24 ip daddr 10.0.0.1 udp dport 53 accept
    # Allow guest DHCP (often handled by AP; shown for completeness)
    ip saddr 0.0.0.0 ip daddr 255.255.255.255 udp dport 67 accept
    # Allow guest web/HTTPS to the simulated upstream only
    ip saddr 10.0.0.0/24 ip daddr 172.16.0.0/16 tcp dport {80, 443} accept
    # Explicitly drop guest access to internal subnet and firewall management
    ip saddr 10.0.0.0/24 ip daddr 192.168.56.0/24 drop
    ip saddr 10.0.0.0/24 ip daddr 10.0.0.1 tcp dport {22, 80, 443} drop
  }
}
```

Explanation: the `forward` chain sees traffic passing through the firewall. `policy drop` is the default-deny baseline. `ct state established,related accept` permits return traffic for allowed connections. The DNS rule lets guests resolve names; the web rule permits only HTTP/HTTPS to the simulated upstream 172.16.0.0/16. The two `drop` rules explicitly deny the internal LAN and the firewall's own management services from guest sources. Apply with:

```bash
sudo nft -f guest-filter.nft
sudo nft list ruleset
```

Purpose: load and display the ruleset. Privileges: root. Expected output: `nft -f` is silent on success; `nft list ruleset` prints the table and chains. Errors: syntax errors print a line number — fix the rule. Verification: `sudo nft list table inet guest_filter`.

3. Start DHCP for the guest subnet on the firewall (or configure the AP). On the firewall use a small `dnsmasq` instance bound to VLAN 20:

```bash
sudo apt install -y dnsmasq
sudo systemctl enable --now dnsmasq
```

Then configure `/etc/dnsmasq.conf` with `interface=enp0s1.20`, `dhcp-range=10.0.0.100,10.0.0.150,12h`. Restart with `sudo systemctl restart dnsmasq`. Expected output: guest clients receive 10.0.0.x addresses.

4. Connect the guest client to `Lab-Guest` and confirm it gets 10.0.0.101:

```bash
ip addr show wlan0 | grep 10.0.0
```

5. Test isolation with a matrix of checks from the guest client:

```bash
# Should fail (guest to internal host)
ping -c 2 192.168.56.101
# Should succeed (guest to its gateway for DNS)
ping -c 2 10.0.0.1
# Should succeed (guest to simulated upstream web)
curl -sS -o /dev/null -w '%{http_code}\n' http://172.16.0.5
# Should fail (guest to firewall SSH)
nc -vz 10.0.0.1 22
```

Purpose: verify rules behave as intended. Expected illustrative output: first command shows `100% packet loss`; gateway ping shows two replies; `curl` prints `200` (or connection result from your simulated server); `nc` shows `Connection refused` or times out. Errors: if the internal ping succeeds, your drop rule is missing or the guest is not actually on VLAN 20 — fix immediately.

6. Verify client isolation between two guest clients (connect a second guest client as 10.0.0.102) by trying `ping -c 2 10.0.0.102` from the first guest. It should fail because AP client isolation blocks peer-to-peer wireless traffic.

7. Capture traffic on the firewall's guest subinterface while running the tests to confirm what is allowed:

```bash
sudo tcpdump -i enp0s1.20 -c 20 -n
```

Expected output: DNS queries to 10.0.0.1 and web traffic to 172.16.0.x appear; any attempt toward 192.168.56.0/24 should show requests but no replies (dropped).

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `ip link add link ... type vlan id N` | Create VLAN subinterface | `link`, `type vlan id` | root | no output | exists → `ip link del` first |
| `ip addr add 10.0.0.1/24 dev ...` | Assign gateway IP | `addr add` | root | no output | wrong dev → check names |
| `nft -f guest-filter.nft` | Load firewall rules | `-f` file | root | silent on success | syntax error → line number |
| `nft list ruleset` | Show active rules | `list ruleset` | root | ruleset text | — |
| `ping -c 2 <ip>` | Test reachability | `-c` count | none | replies or 100% loss | — |
| `curl -sS -o /dev/null -w ...` | Test HTTP access | `-sS`, `-o`, `-w` | none | status code | 000 → blocked/unreachable |
| `nc -vz 10.0.0.1 22` | Test TCP port | `-v` verbose, `-z` scan | none | refused/timeout | — |
| `tcpdump -i enp0s1.20 -n` | Observe guest traffic | `-i`, `-n` | root | packet lines | wrong interface |

## Scripts

A small verification script automates the isolation tests. It uses only standard tools and your own addresses:

```bash
#!/usr/bin/env bash
# guest-isolation-check.sh — verify guest network restrictions from a guest client
set -u
check() {
  local desc="$1"; shift
  echo "== $desc =="
  "$@" && echo "REACHABLE" || echo "BLOCKED"
}
check "guest -> internal host (expect BLOCKED)" ping -c 2 -W 1 192.168.56.101
check "guest -> gateway (expect REACHABLE)" ping -c 2 -W 1 10.0.0.1
check "guest -> firewall SSH (expect BLOCKED)" nc -z -w 2 10.0.0.1 22
echo "== guest -> upstream web (expect HTTP code) =="
curl -sS -o /dev/null -w '%{http_code}\n' http://172.16.0.5 || echo "request failed"
```

Explanation: `check` wraps each test with a label; `ping -W 1` sets a one-second timeout; `nc -z -w 2` tests the port without sending data and with a two-second timeout; `curl` prints the HTTP status. Expected illustrative output:

```text
== guest -> internal host (expect BLOCKED) ==
BLOCKED
== guest -> gateway (expect REACHABLE) ==
REACHABLE
== guest -> firewall SSH (expect BLOCKED) ==
BLOCKED
== guest -> upstream web (expect HTTP code) ==
200
```

## Expected Output

| Test | Expected result | Reason |
|---|---|---|
| Guest ping internal client 192.168.56.101 | Blocked (100% loss) | Explicit drop rule and separate VLAN |
| Guest ping gateway 10.0.0.1 | Allowed | DNS/gateway reachability needed |
| Guest TCP 22 to firewall | Blocked | Management restricted to internal VLAN |
| Guest HTTP to 172.16.0.5 | Allowed | Web access to simulated upstream |
| Guest A ping Guest B | Blocked | AP client isolation |
| Internal client ping guest | Blocked by default policy | No internal-to-guest allow rule |

The final design gives guests only what they need (addressing, DNS, web) and nothing else. That is the principle of least privilege applied to a network; see [[Network-Segmentation]] and [[Guest-Network-Isolation]].

## Packet-Level Explanation

Two mechanisms enforce isolation at different layers:

| Mechanism | Layer | What it blocks |
|---|---|---|
| VLAN tagging (802.1Q) | Layer 2 | Separates broadcast domains so guest and internal frames never mix on the wire |
| Client isolation | Layer 2 (WLAN) | Blocks one wireless guest from sending frames to another guest through the AP |
| Firewall forward rules | Layer 3/4 | Blocks IP packets between guest subnet and internal subnet, and to management ports |
| Default-deny policy | Layer 3/4 | Drops anything not explicitly permitted |

The 802.1Q tag adds a 4-byte header with a VLAN ID (10 or 20) to each Ethernet frame on the trunk; the firewall's subinterfaces accept only frames with their own VLAN ID. When a guest sends a packet to 192.168.56.101, the frame reaches the firewall tagged VLAN 20; the firewall's forward chain matches source 10.0.0.0/24 and destination 192.168.56.0/24 and drops it, so no reply returns. Abnormal behaviour would be an untagged frame from the AP arriving on the trunk (VLAN misconfiguration) or a guest acquiring an address in the internal range (DHCP leak). Defenders detect these by monitoring DHCP responses and VLAN tag consistency; see [[VLAN-Hopping]] and [[NAC-Implementation]] (planned in this domain).

## Security Analysis

An unisolated guest network is dangerous because it extends your trust boundary to strangers. Without client isolation, a guest could scan and attack other guests. Without VLAN separation and firewall rules, a guest could reach your internal file servers, printers, or the AP and firewall management pages. The design here applies least privilege and defence in depth: VLANs separate at Layer 2, the firewall enforces at Layer 3, and client isolation protects peers.

Limitations: a guest with physical access to the wired side of the AP could bypass wireless client isolation; physical security matters. DNS rules shown allow queries to the firewall only; if guests need external DNS, adjust carefully. Captive portals add complexity and are out of scope; see [[Captive-Portal-Abuse]]. Finally, if you truly need internet access for guests, connect the upstream to a real router only in a setting where you are authorised to do so — keep this lab simulated.

## Verification

- [ ] Guest SSID `Lab-Guest` is on VLAN 20 with subnet 10.0.0.0/24.
- [ ] Client isolation is enabled on the guest SSID.
- [ ] Guest client receives 10.0.0.101 via DHCP.
- [ ] Guest cannot ping 192.168.56.101 (blocked).
- [ ] Guest can ping 10.0.0.1 and resolve DNS (allowed).
- [ ] Guest cannot reach firewall SSH/HTTPS management (blocked).
- [ ] Guest can reach only permitted services on simulated upstream.
- [ ] Guest-to-guest ping fails (client isolation).
- [ ] Internal and firewall configs were backed up for rollback.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Guest gets no IP | DHCP not bound to VLAN 20 | Check dnsmasq `interface=enp0s1.20` and restart |
| Guest can reach internal LAN | Missing drop rule or wrong VLAN mapping | Verify `nft list ruleset` and AP VLAN assignment |
| Guest has no web access | Default drop too broad or wrong upstream range | Confirm web allow rule matches 172.16.0.0/16 |
| Subinterfaces will not come up | Parent interface wrong or 802.1Q offload | Check `ip link` names and AP trunk config |
| Guest-to-guest ping succeeds | Client isolation not enabled on AP | Enable AP/AP isolation for the guest SSID |

## Cleanup

> [!warning]+ Removing firewall rules can change reachability. Work on your own firewall and keep an out-of-band session available.

1. Remove the test ruleset and VLAN subinterfaces:

```bash
sudo nft delete table inet guest_filter
sudo ip link del enp0s1.20
sudo ip link del enp0s1.10
```

Verification: `nft list ruleset` no longer shows `guest_filter`; `ip -br addr show` no longer lists the subinterfaces. If you use `nftables.service`, remember that a flush at service restart may already remove them.

2. On the AP, delete the `Lab-Guest` SSID and restore the original configuration from backup. Power down test clients.

3. Remove the verification script and any captured files if not needed. Stop dnsmasq if you started it only for this lab: `sudo systemctl stop dnsmasq`.

## Questions

1. Why is a separate subnet not enough on its own; why do you also need firewall rules?
2. What does wireless client isolation block that VLANs do not, and vice versa?
3. Explain how the default-deny `forward` policy plus explicit allow rules implements least privilege.
4. What would happen if the guest VLAN accidentally used 192.168.56.0/24 as well?
5. Name two ways a guest might bypass these controls and how you would mitigate each.

## References

- [IEEE 802.1Q-2022 — Bridges and Bridged Networks (VLAN tagging)](https://standards.ieee.org/ieee/802.1Q/7251/) — IEEE, 2022. Accessed 2026-11-23.
- [IEEE 802.11-2020 Standard — Part 11: Wireless LAN MAC and PHY Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2020. Accessed 2026-11-23.
- [nftables(8) manual page](https://man7.org/linux/man-pages/man8/nft.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [CISA: Secure by Design](https://www.cisa.gov/securebydesign) — CISA, current. Accessed 2026-11-23.
- [Wi-Fi Alliance: Wi-Fi Security](https://www.wi-fi.org/discover-wi-fi/security) — Wi-Fi Alliance, current. Accessed 2026-11-23.
