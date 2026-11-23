---
title: "Lab: Configure WPA2 and WPA3"
aliases:
  - WPA2 WPA3 Lab
  - WPA Configuration Lab
tags:
  - network-security
  - wireless-security
  - lab
  - wpa
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Configure WPA2 and WPA3

> [!info]+ Key idea
>
> WPA2-Personal and WPA3-Personal protect a network in fundamentally different ways: WPA2 uses a shared password and a four-way handshake that permits offline guessing, while WPA3 uses SAE (Simultaneous Authentication of Equals) to resist that guessing. This lab configures both modes on your own AP and compares the beacons and handshakes each produces.

> [!warning]+ Strict scope — read first
>
> Configure ONLY your own access point and use ONLY your own client devices. Never test against, probe, deauthenticate, or capture any network you do not own. Do not attempt to recover anyone's real password. Keep all activity on an isolated test AP with dummy credentials.

## Title

Configure WPA2-Personal and WPA3-Personal: Modes, Handshakes, and Compatibility

## Objective

You will configure your own AP first for WPA2-Personal (AES/CCMP) and then for WPA3-Personal (SAE), connect a test client in each mode, and capture the beacons and association exchanges. You will compare the RSN elements and explain the practical differences in security and client compatibility between the two modes.

## Difficulty

Intermediate. You need beacon capture skills from [[Inspect-Own-Access-Point]] and handshake concepts from [[Analyze-Wireless-PCAP]].

## Learning Outcomes

After completing this lab you will be able to:

- Configure WPA2-Personal and WPA3-Personal on your own AP.
- Identify each mode from the RSN element: PSK versus SAE authentication suite.
- Explain why WPA3-SAE resists offline dictionary attacks while WPA2-PSK does not.
- Explain transition mode (WPA2/WPA3 mixed) and its security drawback.
- Choose an appropriate mode given a mix of old and new client devices.

## Prerequisites

- [[Configure-Secure-Access-Point]] completed, or equivalent AP hardening.
- Understanding of the WPA2 four-way handshake; see [[WPA2-Personal]], [[WPA3-Personal]], and [[WPA2]] / [[WPA3]].
- An AP that supports both WPA2 and WPA3 (many 802.11ax APs do) and at least one client that supports WPA3.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| AP administration web interface | Configure security modes | vendor firmware |
| Wireshark / TShark | Compare beacons and handshakes | 4.x |
| `iw`, `tcpdump` | Monitor-mode capture | 5.x / 4.99x |
| Test client devices | Associate in each mode | current OS |

## Lab Environment

- One AP you own on an isolated network with management IP 192.168.56.1.
- One modern client that supports WPA3 (for example a recent laptop or phone) and, optionally, one older client that supports only WPA2, to observe compatibility.
- A monitor-mode Linux adapter for capture.
- Dummy test passphrase: `Lab-Only-Password-123` (use a longer random value for any real deployment).

## Network Topology

```mermaid
flowchart LR
    subgraph PHASE["Same AP, two configurations"]
        A2["Phase A: WPA2-Personal<br/>RSN auth = PSK"]
        A3["Phase B: WPA3-Personal<br/>RSN auth = SAE"]
    end
    CLIENT["Your test client"]
    MON["Monitor adapter<br/>captures beacon + handshake"]
    A2 --> CLIENT
    A3 --> CLIENT
    A2 --> MON
    A3 --> MON
```

The diagram shows the same AP in two configurations. In phase A the RSN element advertises PSK; in phase B it advertises SAE. Your monitor adapter records both so you can compare them side by side.

## IP Addressing Plan

| Device | Interface | IP address | Purpose |
|---|---|---|---|
| Your AP | wired management | 192.168.56.1 | Administration on isolated network |
| Your AP | wireless LAN | 192.168.56.1 (gateway) | DHCP/gateway for test clients |
| Test client (WPA2 phase) | wireless | 192.168.56.101 | Association phase A |
| Test client (WPA3 phase) | wireless | 192.168.56.102 | Association phase B |
| DHCP pool | LAN | 192.168.56.100–192.168.56.150 | Test clients only |
| Monitor adapter | monitor | none | Passive capture |

Private 192.168.56.0/24 only. Keep the AP isolated from production networks.

## Safety Requirements

> [!warning]+ Authorized, isolated testing
>
> Only your own AP and clients are in scope. Do not scan, probe, or deauthenticate any other network. Do not capture or analyse third-party traffic. Use dummy passphrases and keep the test network isolated.

- Set the correct regulatory domain and legal channel before enabling the radio; see [[Identify-Wireless-Channels-Lab]].
- Back up the AP configuration before switching modes so you can roll back.
- Be aware that switching to WPA3-only will disconnect older clients; this is expected and is confined to your own test devices.
- Do not use deauthentication to force reconnection; simply disconnect and reconnect your own client through its OS.
- Protected Management Frames (PMF / 802.11w) are mandatory in WPA3; confirm your client supports them.

## Initial Configuration

1. Confirm AP management reachability and log in with your recorded admin credentials (from [[Configure-Secure-Access-Point]]). Back up the current configuration.

```bash
ping -c 3 192.168.56.1
```

Purpose: verify management connectivity. Expected output: three replies. Errors: `unreachable` means check cabling and IP.

2. Prepare a monitor capture workspace and confirm tools:

```bash
mkdir -p ~/wpa-lab && cd ~/wpa-lab
tshark --version | head -n 2
```

Purpose: create workspace and verify TShark is installed. Expected output: TShark version line such as `TShark (Wireshark) 4.x.x`.

## Step-by-Step Procedure

### Phase A — WPA2-Personal

1. In the AP web interface set Security Mode to WPA2-Personal (sometimes labelled WPA2-PSK or WPA2-AES). Set the passphrase to `Lab-Only-Password-123`. Ensure the cipher is AES/CCMP, not TKIP. Set PMF to optional for now. Save and apply.

2. Connect your test client using the passphrase. Confirm it associates and receives 192.168.56.101.

3. Capture the beacon and handshake:

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up
sudo iw dev wlan0 set channel 6
sudo tcpdump -i wlan0 -c 8 'type mgt subtype beacon' -w wpa2-beacon.pcap
```

Purpose: capture beacons advertising WPA2. Expected output: packet count. Verification: `tcpdump -r wpa2-beacon.pcap -c 1 -vv` shows `Authentication suites: PSK`.

4. If you generated a handshake capture of your own client, filter with `eapol` in Wireshark to see four EAPOL messages, as in [[Analyze-Wireless-PCAP]].

### Phase B — WPA3-Personal

5. In the AP web interface change Security Mode to WPA3-Personal (WPA3-SAE). Set the same passphrase. Apply. Note that PMF becomes required — the AP may enforce this automatically.

6. Reconnect your test client. Older clients that lack WPA3 will fail; that is expected. Confirm the modern client associates and receives 192.168.56.102.

7. Capture the new beacon:

```bash
sudo tcpdump -i wlan0 -c 8 'type mgt subtype beacon' -w wpa3-beacon.pcap
tcpdump -r wpa3-beacon.pcap -c 1 -vv
```

Expected output: the RSN element now shows `Authentication suites: SAE` and PMF required. Verification: Wireshark filter `wlan.fc.type_subtype == 0x08`, expand RSN element.

8. Compare the two captures with TShark, extracting the RSN authentication suite field:

```bash
tshark -r wpa2-beacon.pcap -Y 'wlan.fc.type_subtype == 0x08' \
  -T fields -e wlan.rsn.akms.type | head -n 1
tshark -r wpa3-beacon.pcap -Y 'wlan.fc.type_subtype == 0x08' \
  -T fields -e wlan.rsn.akms.type | head -n 1
```

Purpose: print the Authentication and Key Management (AKM) type from each beacon. Expected illustrative output: `PSK` (or `0x000fac02`) for WPA2 and `SAE` (or `0x000fac08`) for WPA3. Values may appear as hex OUI suffixes depending on TShark version; interpret `ac02` as PSK and `ac08` as SAE.

### Phase C — Transition mode (observation)

9. If your AP offers WPA2/WPA3 transition (mixed) mode, select it, reconnect a client, and capture a beacon. Observe that the RSN element lists both PSK and SAE suites. Note the drawback: a client can still choose the weaker PSK path, so an attacker can downgrade a WPA3-capable client to WPA2 and exploit offline guessing. For this reason prefer WPA3-only where all clients support it; see [[WPA3-Deployment]].

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `ping -c 3 192.168.56.1` | Verify AP management | `-c` count | none | three replies | unreachable → check link |
| `iw dev wlan0 set type monitor` | Enable monitor mode | `set type monitor` | root | no output | unsupported adapter |
| `iw dev wlan0 set channel 6` | Tune to AP channel | `set channel <n>` | root | no output | illegal channel |
| `tcpdump -i wlan0 -c 8 'type mgt subtype beacon' -w file.pcap` | Capture beacons | `-i`, `-c`, filter, `-w` | root | listening/count | wrong channel |
| `tcpdump -r file.pcap -c 1 -vv` | Decode beacon | `-r`, `-vv` | none | RSN text | truncated file |
| `tshark -r file -Y filter -T fields -e wlan.rsn.akms.type` | Extract AKM suite | `-Y`, `-T`, `-e` | none | PSK or SAE | empty → wrong filter |

## Scripts

A comparison script captures a beacon in each mode and prints the AKM type. Run it once per phase after configuring the AP:

```bash
#!/usr/bin/env bash
# compare-wpa-mode.sh — capture your own AP's beacon and report its AKM suite
set -euo pipefail
IFACE="wlan0"
LABEL="${1:?usage: compare-wpa-mode.sh <wpa2|wpa3>}"
OUTFILE="${LABEL}-beacon.pcap"
sudo ip link set "$IFACE" down
sudo iw dev "$IFACE" set type monitor
sudo ip link set "$IFACE" up
sudo iw dev "$IFACE" set channel 6
sudo tcpdump -i "$IFACE" -c 8 'type mgt subtype beacon' -w "$OUTFILE"
echo "AKM suite for $LABEL:"
tshark -r "$OUTFILE" -Y 'wlan.fc.type_subtype == 0x08' \
  -T fields -e wlan.rsn.akms.type | head -n 1
```

Explanation: `LABEL` comes from the command argument so the output file is named for the mode; the final TShark command prints the RSN AKM suite from the first beacon. Run `bash compare-wpa-mode.sh wpa2` in phase A and `bash compare-wpa-mode.sh wpa3` in phase B. Illustrative output:

```text
AKM suite for wpa2:
PSK
AKM suite for wpa3:
SAE
```

## Expected Output

| Aspect | WPA2-Personal | WPA3-Personal |
|---|---|---|
| RSN authentication suite | PSK | SAE |
| Key exchange | Four-way handshake from shared PSK | SAE "dragonfly" handshake, then four-way handshake |
| Offline dictionary attack | Possible from captured handshake | Resisted by design |
| PMF / 802.11w | Optional | Required |
| Client support | Nearly universal | Requires newer devices |
| Forward secrecy | No (compromise of PSK exposes past traffic) | Yes (SAE provides forward secrecy) |
| Recommended use | Legacy clients only | Preferred where supported |

The decisive observation from your captures: the AKM suite field changes from PSK to SAE. That single value tells a defender which security properties the network has.

## Packet-Level Explanation

The RSN AKM suite list encodes the key-management method:

| Suite | Meaning | Version |
|---|---|---|
| PSK (`00:0f:ac:02`) | Pre-shared key, WPA2-Personal | 802.11i / WPA2 |
| SAE (`00:0f:ac:08`) | Simultaneous Authentication of Equals, WPA3-Personal | WPA3 / 802.11ax era |
| 802.1X (`00:0f:ac:01`) | Enterprise authentication | WPA/WPA2-Enterprise |
| OWE (`00:0f:ac:12`) | Opportunistic Wireless Encryption (open but encrypted) | WPA3 era |

Communication sequence: in WPA2 the AP broadcasts a beacon with PSK, the client associates, and the four-way handshake derives keys from the PSK plus nonces. In WPA3 the beacon advertises SAE, and the client and AP perform an SAE exchange (a password-authenticated key exchange based on a Dragonfly-like protocol) before a four-way handshake; no usable offline verification data is exposed. Abnormal behaviour: a beacon advertising SAE while the AP actually falls back to PSK for some clients (a transition-mode downgrade risk), or a PSK network where PMF is absent and deauthentication frames can be forged. Defenders detect downgrade attempts by monitoring AKM suites in beacons from their own BSSIDs; see [[Rogue-AP-Detection]] and [[Protected-Management-Frames]].

## Security Analysis

WPA3-Personal is the stronger choice because SAE resists offline dictionary attacks and provides forward secrecy, meaning a later compromise of the password does not decrypt previously recorded traffic. WPA2-Personal remains widely compatible but its handshake allows an attacker who records it to test password guesses offline (see [[Analyze-Wireless-PCAP]]). Transition mode is a pragmatic bridge for mixed client fleets but weakens the guarantee because a WPA3-capable client can be steered to PSK. For enterprise environments, WPA2/WPA3-Enterprise with 802.1X and per-user credentials avoids shared passwords entirely; see [[WPA2-Enterprise]] and [[WPA3-Enterprise]].

Limitations of this lab: some APs label modes differently (for example "WPA3-SAE" or "WPA3-Personal transition"). Client support varies, and an older client may fail WPA3-only. Also, SAE does not make a weak password strong; a short guessable passphrase is still risky. Always choose a long random passphrase.

## Verification

- [ ] Phase A beacon shows AKM suite PSK and CCMP cipher.
- [ ] Phase B beacon shows AKM suite SAE and PMF required.
- [ ] The modern client associated successfully in both phases.
- [ ] An older client (if tested) failed in WPA3-only mode as expected.
- [ ] Transition mode, if tested, lists both PSK and SAE and its downgrade drawback is understood.
- [ ] Configuration was backed up before changes.
- [ ] Only your own AP and clients were used; no third-party network was touched.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Client will not connect in WPA3 mode | Client lacks WPA3 support | Use a newer client, or WPA2/transition temporarily |
| Beacon still shows PSK after switching | AP change not applied or cached | Re-apply settings and reconnect client |
| Cannot find `wlan.rsn.akms.type` field | Older TShark version | Read the AKM visually in Wireshark's RSN tree |
| PMF error on client | Client does not support 802.11w | Use WPA2 with PMF optional for that client |
| No beacon captured | Wrong channel | Confirm channel with `iw dev wlan0 info` |

## Cleanup

1. Restore managed mode on the monitor adapter:

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type managed
sudo ip link set wlan0 up
```

Verification: `iw dev wlan0 info` shows `type managed`.

2. Restore the AP's original configuration from the backup if this was a temporary lab setup, or keep WPA3-only if the AP is a dedicated test device and all your clients support it. Document the final mode.

3. Remove capture files `wpa2-beacon.pcap`, `wpa3-beacon.pcap`, and any transition capture if not needed. Remove notes containing the test passphrase in plain text.

## Questions

1. What single RSN field distinguishes WPA2-Personal from WPA3-Personal in a beacon?
2. Why does WPA3-SAE resist offline dictionary attacks that work against WPA2-PSK?
3. What is the security drawback of WPA2/WPA3 transition mode?
4. Why is PMF mandatory in WPA3?
5. If you must support one legacy WPA2-only device, how would you design the wireless security configuration to minimise risk?

## References

- [Wi-Fi Alliance: Wi-Fi Certified WPA3](https://www.wi-fi.org/discover-wi-fi/wpa3) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [Wi-Fi Alliance: Wi-Fi Security](https://www.wi-fi.org/discover-wi-fi/security) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [IEEE 802.11-2020 Standard — Part 11: Wireless LAN MAC and PHY Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2020. Accessed 2026-11-23.
- [RFC 7664: Dragonfly Key Exchange](https://www.rfc-editor.org/rfc/rfc7664) — IETF, 2015. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [Wireshark: IEEE 802.11 display filter reference](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
