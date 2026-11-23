---
title: "Lab: Detect a Simulated Rogue Access Point"
aliases:
  - Rogue AP Detection Lab
  - Simulated Rogue AP Lab
tags:
  - network-security
  - wireless-security
  - lab
  - detection
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Detect a Simulated Rogue Access Point

> [!info]+ Key idea
>
> A rogue access point is an unauthorised AP on your own network. You can learn to detect one safely by simulating it with a second AP you own, then comparing its beacon against your approved-AP inventory. Detection is a matter of noticing a BSSID, SSID, channel, or security setting that does not match what you expect.

> [!warning]+ Strict scope — read first
>
> Simulate the rogue AP only with hardware you own (a spare AP or a USB adapter running `hostapd` in your isolated lab). Never broadcast a spoofed copy of a real SSID that belongs to someone else, never probe or deauthenticate nearby networks, and never connect a client to a network you do not own. Your "rogue" must be a clearly labelled test device on your own bench.

## Title

Detect a Simulated Rogue Access Point: Beacon Fingerprinting and Inventory Comparison

## Objective

You will stand up a second, clearly labelled test AP to play the role of a rogue, capture its beacons from a monitor-mode adapter, and write a small Python script that compares observed beacons against a known-good inventory of your approved APs. You will then identify the rogue by its unexpected BSSID and SSID, and document how a defender would investigate and remediate the real thing. No attacks on third parties occur.

## Difficulty

Intermediate. You need Python basics, monitor-mode capture from earlier labs, and the concepts in [[Rogue-Access-Points]] and [[Rogue-AP-Detection]].

## Learning Outcomes

After completing this lab you will be able to:

- Explain what makes an AP "rogue" and the risks it poses (backdoor, credential capture, MITM).
- Simulate a rogue AP safely using only your own hardware in an isolated lab.
- Extract SSID, BSSID, channel, and RSN settings from captured beacons with Python.
- Compare an observed beacon inventory against an approved list to flag anomalies.
- Explain detection and mitigation options including WIDS, 802.1X, and physical port controls.

## Prerequisites

- [[Inspect-Own-Access-Point]] and [[Identify-Wireless-Channels-Lab]] completed.
- An approved AP already configured and documented (from [[Configure-Secure-Access-Point]]).
- Python 3.11+ with `scapy` installed in a virtual environment; see the Python labs in this module for venv setup.
- A second AP or a `hostapd`-capable adapter to act as the simulated rogue.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Approved AP | Your known-good access point | vendor firmware |
| Second AP / `hostapd` | Simulated rogue on your bench | hostapd 2.x |
| `iw`, `tcpdump` | Monitor-mode beacon capture | 5.x / 4.99x |
| Python 3.11 + `scapy` | Parse beacons and compare inventory | Python 3.11, Scapy 2.5 |
| Wireshark | Visual confirmation of beacon fields | 4.x |

## Lab Environment

- Approved AP: SSID `Lab-Secure`, BSSID `aa:bb:cc:dd:ee:ff`, channel 6, WPA2/WPA3.
- Simulated rogue: a second device you own, SSID `Lab-Rogue-Test`, BSSID `00:11:22:33:44:55`, channel 6, open or weak security, labelled with a sticky note "TEST ROGUE — MINE". It is placed next to the approved AP on your bench, not deployed near others.
- Monitor-mode Linux adapter to capture both APs' beacons.
- The lab is isolated with no path to production networks. Only your own devices transmit.

## Network Topology

```mermaid
flowchart LR
    GOOD["Approved AP<br/>Lab-Secure<br/>BSSID aa:bb:cc:dd:ee:ff<br/>ch 6, WPA2/3"]
    ROGUE["Simulated rogue (yours)<br/>Lab-Rogue-Test<br/>BSSID 00:11:22:33:44:55<br/>ch 6, open"]
    MON["Monitor adapter<br/>passive capture"]
    ANALYST["Your analysis VM<br/>inventory comparison"]
    GOOD -->|"beacon"| MON
    ROGUE -->|"beacon"| MON
    MON -->|"capture file"| ANALYST
```

The diagram shows two APs you own broadcasting on the same channel. Your monitor adapter hears both. The analyst VM compares what it hears with an approved inventory; the rogue stands out because its BSSID and SSID are not on the list.

## IP Addressing Plan

| Device | Interface | IP address | Purpose |
|---|---|---|---|
| Approved AP | management | 192.168.56.1 | Known-good device, isolated management |
| Simulated rogue | management | 192.168.56.2 | Test device on your bench only |
| Analysis VM | host-only | 192.168.56.10 | Runs capture and comparison |
| DHCP pool | lab | 192.168.56.100–150 | Test clients only |
| Monitor adapter | monitor | none | Passive capture |

No public addresses. The rogue's management address is on the lab network and never routed elsewhere.

## Safety Requirements

> [!warning]+ Keep the simulation bounded
>
> The simulated rogue must be hardware you own, clearly labelled, operating only in your isolated lab. Do not clone the SSID of a real network that belongs to anyone else, do not place the rogue where it could be mistaken for a production AP, and do not deauthenticate clients to force them onto it. This lab listens only.

- Broadcast only your own test SSIDs (`Lab-Secure` and `Lab-Rogue-Test`).
- Choose a legal channel and set the correct regulatory domain; see [[Identify-Wireless-Channels-Lab]].
- Do not collect real credentials. If you test client association, use only a test client and the dummy passphrase `Lab-Only-Password-123`.
- Return the rogue device to a safe state in Cleanup so it is not left transmitting.
- Remember that real rogue-AP remediation on a production network requires authorisation and often legal/HR involvement; this lab teaches the detection technique, not vigilantism.

## Initial Configuration

1. Confirm the approved AP is on channel 6 and its BSSID is recorded as `aa:bb:cc:dd:ee:ff`. Note its security mode.

2. Configure the simulated rogue on your second device. If using `hostapd` on a Linux adapter, a minimal configuration file looks like this:

```ini
# hostapd-rogue.conf — clearly labelled TEST device on your own bench
interface=wlan1
driver=nl80211
ssid=Lab-Rogue-Test
hw_mode=g
channel=6
auth_algs=1
wmm_enabled=0
```

Purpose: define a test AP that broadcasts an open SSID on channel 6. Explanation: `interface=wlan1` is the second adapter you dedicate to the test; `ssid=Lab-Rogue-Test` names it clearly; `hw_mode=g` selects 2.4 GHz; `channel=6` matches the approved AP so both appear in one capture; `auth_algs=1` means open authentication (deliberately weak, to be detectable). Start it with:

```bash
sudo hostapd hostapd-rogue.conf
```

Expected output: `wlan1: AP-ENABLED`. Privileges: root. Errors: `Failed to initialize driver` means the adapter does not support AP mode; use a second AP device instead. Stop with Ctrl+C when done.

3. Put your monitor adapter into monitor mode on channel 6 and capture a mixed set of beacons:

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up
sudo iw dev wlan0 set channel 6
sudo tcpdump -i wlan0 -c 40 'type mgt subtype beacon' -w beacon-survey.pcap
```

Purpose: collect beacons from both of your APs. Expected output: packet count; verification with `tcpdump -r beacon-survey.pcap -c 2 -vv` shows both SSIDs.

## Step-by-Step Procedure

1. Inspect the capture visually in Wireshark with filter `wlan.fc.type_subtype == 0x08`. You should see beacons from `Lab-Secure` (BSSID aa:bb:cc:dd:ee:ff) and `Lab-Rogue-Test` (BSSID 00:11:22:33:44:55). The rogue's RSN element is absent or weak (open), which is another indicator.

2. Set up the Python analysis environment (complete virtual-environment setup):

```bash
python3 -m venv ~/wids-venv
source ~/wids-venv/bin/activate
python -m pip install --upgrade pip
python -m pip install scapy
```

Purpose: create an isolated Python environment and install Scapy. `python3 -m venv` creates the environment; `source` activates it; `pip install scapy` adds the packet library. Expected output: `Successfully installed scapy-2.5.0` (version may vary). Errors: `ensurepip not available` on Debian-based systems → install `python3-venv` with `sudo apt install python3-venv`. Verification: `python -c "import scapy; print(scapy.__version__)"`.

3. Write the inventory comparison script below and run it against your capture. The approved inventory is a hardcoded list of dictionaries representing only your own devices.

```python
#!/usr/bin/env python3
"""Compare captured beacons with an approved AP inventory.

Reads a prepared capture of your OWN APs and flags any beacon whose
BSSID is not on the approved list. Passive analysis only; transmits nothing.
"""
import logging
from scapy.all import RadioTap, Dot11, Dot11Beacon, Dot11Elt, rdpcap

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")

CAPTURE = "beacon-survey.pcap"

# Only your own, authorised devices belong in this list.
APPROVED = {
    "aa:bb:cc:dd:ee:ff": {"ssid": "Lab-Secure", "channel": 6},
}

def parse_beacons(path):
    """Return a set of (bssid, ssid, channel) seen in the capture."""
    seen = set()
    for pkt in rdpcap(path):
        if not (pkt.haslayer(Dot11Beacon) and pkt.haslayer(RadioTap)):
            continue
        bssid = pkt[Dot11].addr3.lower()
        ssid, channel = "", None
        elt = pkt[Dot11Elt]
        while isinstance(elt, Dot11Elt):
            if elt.ID == 0:                       # SSID element
                ssid = elt.info.decode("utf-8", "replace")
            elif elt.ID == 3:                     # DS Parameter Set = channel
                channel = elt.info[0] if elt.info else None
            elt = elt.payload
        seen.add((bssid, ssid, channel))
    return seen

def main():
    observed = parse_beacons(CAPTURE)
    logging.info("Observed %d distinct APs", len(observed))
    for bssid, ssid, channel in sorted(observed):
        if bssid in APPROVED:
            expected = APPROVED[bssid]
            state = "APPROVED"
            if ssid != expected["ssid"] or channel != expected["channel"]:
                state = "MISMATCH"
        else:
            state = "ROGUE?"          # not on your list - investigate
        print(f"{state:9} BSSID={bssid} SSID={ssid!r} channel={channel}")

if __name__ == "__main__":
    main()
```

Line-by-line explanation of the important parts:

- `from scapy.all import ...` imports the Scapy classes needed: `RadioTap` (capture metadata), `Dot11` (the 802.11 MAC header), `Dot11Beacon` (identifies a beacon frame), `Dot11Elt` (tagged parameters), and `rdpcap` (read a capture file).
- `logging.basicConfig(...)` configures the Python standard-library `logging` module so information messages print with a level prefix; this is the required standard-library logging approach.
- `APPROVED` is a dictionary of only your own devices keyed by BSSID; real deployments would load this from a managed inventory system.
- `parse_beacons()` loops over each packet with `rdpcap`; the `haslayer` checks skip non-beacon frames; `pkt[Dot11].addr3` is the BSSID.
- The `while isinstance(elt, Dot11Elt)` loop walks tagged parameters: element ID 0 is the SSID, ID 3 is the DS Parameter Set whose first byte is the channel number.
- `main()` classifies each observed AP as `APPROVED`, `MISMATCH`, or `ROGUE?` and prints a report. It transmits nothing; all work is on the capture file.

Run it:

```bash
python detect_rogue.py
```

Expected illustrative output:

```text
INFO: Observed 2 distinct APs
APPROVED  BSSID=aa:bb:cc:dd:ee:ff SSID='Lab-Secure' channel=6
ROGUE?    BSSID=00:11:22:33:44:55 SSID='Lab-Rogue-Test' channel=6
```

The second line flags the simulated rogue because it is not in your approved list.

4. Extension (optional): also flag a security downgrade. Add a check for an RSN element (`Dot11EltRSN`, ID 48) and warn when an AP broadcasting your approved SSID has no RSN element — a sign of an evil twin offering an unprotected network. This links to [[Evil-Twin-Attacks]].

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `iw dev wlan0 set type monitor` | Enable monitor mode | `set type monitor` | root | no output | unsupported adapter |
| `iw dev wlan0 set channel 6` | Tune to channel | `set channel <n>` | root | no output | illegal channel |
| `tcpdump -i wlan0 -c 40 'type mgt subtype beacon' -w file.pcap` | Capture beacons | `-i`, `-c`, filter, `-w` | root | listening/count | wrong channel |
| `hostapd hostapd-rogue.conf` | Start your simulated rogue AP | config file | root | `AP-ENABLED` | driver unsupported |
| `python3 -m venv ~/wids-venv` | Create Python environment | `venv` | none | no output | missing python3-venv |
| `python -m pip install scapy` | Install Scapy in venv | `install` | none | success line | network/offline |
| `python detect_rogue.py` | Run comparison | — | none (venv active) | classification report | capture missing |

## Scripts

The complete `detect_rogue.py` script is in Step 3 above. It is self-contained: the only external dependency is Scapy, installed in a virtual environment; logging uses the Python standard library. It is passive (read-only on a capture file) and safe to run anywhere, because it never puts a radio into transmit mode. For a production deployment you would replace the hardcoded `APPROVED` dictionary with a query to your wireless controller or asset database, and run the comparison continuously on sensor capture; see [[Wireless-Intrusion-Detection]].

## Expected Output

| Beacon | BSSID | SSID | Channel | Security | Classification |
|---|---|---|---|---|---|
| Approved AP | aa:bb:cc:dd:ee:ff | Lab-Secure | 6 | WPA2/3 | APPROVED |
| Simulated rogue | 00:11:22:33:44:55 | Lab-Rogue-Test | 6 | Open | ROGUE? |

The detection signal is the BSSID: every real AP has a unique MAC address, so a beacon from a BSSID you never authorised is the strongest indicator. A secondary signal is security downgrade (your SSID broadcast with no RSN). The script's purpose is to turn a manual comparison into a repeatable check; the underlying technique is inventory comparison, the basis of WIDS (wireless intrusion detection).

## Packet-Level Explanation

Beacon fields used for rogue detection:

| Field | Why it matters for detection |
|---|---|
| Address 3 / BSSID | Unique per AP radio; unknown BSSID is the primary rogue indicator |
| SSID element (ID 0) | A familiar SSID from an unknown BSSID suggests an evil twin |
| DS Parameter Set (ID 3) | Unexpected channel may indicate an unmanaged device |
| RSN element (ID 48) | Missing or weaker security than expected suggests downgrade |
| Capability Information | Privacy bit clear while your SSID should be protected is suspicious |

Communication sequence: both of your APs broadcast beacons; the monitor adapter receives both; the script classifies them. Normal behaviour is that only approved BSSIDs appear. Abnormal behaviour is any new BSSID, an approved SSID from a new BSSID, or a security downgrade. Defenders detect rogues by deploying sensors that continuously collect beacons and compare against inventory; a real investigation would then triangulate the device physically and check which switch port it is plugged into. Mitigation includes 802.1X port authentication so an unauthorised wired AP cannot connect, WIDS alerts, and physical port security; see [[Rogue-AP-Detection]] and [[Unauthorized-Access-Points]].

## Security Analysis

Rogue APs matter because they can bypass wired perimeter controls. An employee plugging in a small AP creates a backdoor into the internal network; an attacker nearby can run an evil twin that mimics your SSID to capture credentials. Detection is the first step: you cannot remove what you cannot see. The layering that helps:

- Wireless inventory and WIDS detect unauthorised beacons.
- 802.1X on wired ports (NAC) prevents an unapproved AP from getting network access.
- Management frame protection makes it harder for an attacker to impersonate your AP's frames.
- Client-side certificate validation (enterprise EAP) prevents clients from trusting an evil twin.

Limitations of this lab: your simulated rogue uses an obviously different SSID; real rogues may clone your SSID exactly (evil twin), so BSSID comparison becomes essential. A passive capture only sees APs on the channel you monitor; a real WIDS scans all channels. Also, detecting a beacon does not tell you where the device is — physical triangulation is a separate skill. Never attempt to disable someone else's device; follow your organisation's authorisation process.

## Verification

- [ ] Both APs are your own hardware, labelled and on the isolated lab network.
- [ ] `hostapd` reported `AP-ENABLED` (or your second AP is transmitting).
- [ ] The capture contains beacons for both `Lab-Secure` and `Lab-Rogue-Test`.
- [ ] The Python script ran inside the virtual environment with Scapy installed.
- [ ] Output classifies aa:bb:cc:dd:ee:ff as APPROVED and 00:11:22:33:44:55 as ROGUE?.
- [ ] You can explain why BSSID is a stronger indicator than SSID.
- [ ] No third-party network was probed, spoofed, or attacked.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `hostapd` fails to start | Adapter lacks AP mode | Use a second physical AP instead |
| Script sees one AP only | Both APs on different channels | Set both to channel 6 and recapture |
| `ModuleNotFoundError: scapy` | venv not active | Run `source ~/wids-venv/bin/activate` |
| SSID decodes as gibberish | Hidden SSID or encoding | Decode with `"replace"` as in script; note hidden SSID limitation |
| Many unknown BSSIDs appear | Neighbours' APs in range | Ignore all but your two test SSIDs; never investigate others |

## Cleanup

1. Stop the simulated rogue. If you used `hostapd`, press Ctrl+C in its terminal, then restore that adapter to managed mode:

```bash
sudo ip link set wlan1 down
sudo iw dev wlan1 set type managed
sudo ip link set wlan1 up
```

Verification: `hostapd` process ended; `iw dev wlan1 info` shows `type managed`. If you used a second AP, power it down and remove the "TEST ROGUE" label. Confirm it no longer broadcasts.

2. Restore the monitor adapter `wlan0` to managed mode the same way.

3. Deactivate and optionally delete the Python virtual environment: `deactivate`, then `rm -rf ~/wids-venv` if no longer needed. Remove `beacon-survey.pcap` and `detect_rogue.py` if you do not want to keep them.

4. Restore the approved AP to its prior state if you changed anything. Confirm only your intended SSID remains.

## Questions

1. Why is an unknown BSSID a stronger rogue indicator than an unknown SSID?
2. How does an evil twin differ from the simple rogue simulated here, and why is it harder to detect?
3. What is the role of an approved-AP inventory in WIDS?
4. Name two wired-side controls that prevent an unauthorised AP from becoming a rogue.
5. Why must a real-world rogue-AP investigation follow an authorisation process rather than immediate action?

## References

- [IEEE 802.11-2020 Standard — Part 11: Wireless LAN MAC and PHY Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2020. Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
- [hostapd documentation](https://w1.fi/hostapd/) — hostapd project (Jouni Malinen), current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [Wi-Fi Alliance: Wi-Fi Security](https://www.wi-fi.org/discover-wi-fi/security) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [Python logging documentation](https://docs.python.org/3/library/logging.html) — Python Software Foundation, current. Accessed 2026-11-23.
