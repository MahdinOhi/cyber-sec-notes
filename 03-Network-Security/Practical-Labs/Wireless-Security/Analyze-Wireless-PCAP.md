---
title: "Lab: Analyze a Wireless Packet Capture"
aliases:
  - Wireless PCAP Lab
  - 802.11 PCAP Analysis
tags:
  - network-security
  - wireless-security
  - lab
  - pcap
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Analyze a Wireless Packet Capture

> [!info]+ Key idea
>
> A prepared wireless capture lets you study the 802.11 frame exchange — beacon, probe, authentication, association, and the WPA2 four-way handshake — without generating any radio traffic of your own. Reading the handshake teaches you exactly what a passive listener can and cannot learn.

> [!warning]+ Strict scope — read first
>
> Use ONLY a prepared capture supplied for this course or a capture you made yourself from your own AP and own client. Never capture third-party traffic, never deauthenticate or probe any network, and never attempt to recover a real password. If a capture contains frames from networks you do not own, treat them as out of scope and do not analyse those SSIDs.

## Title

Analyze a Wireless PCAP: Beacons, Association, and the WPA2 Four-Way Handshake

## Objective

You will open a prepared 802.11 capture in Wireshark and TShark, filter the management and EAPOL (EAP over LAN — the protocol that carries the four-way handshake frames) traffic, reconstruct the sequence a client follows to join a network, and identify the fields in each handshake message. You will explain why capturing the handshake does not by itself reveal the password, but can enable an offline dictionary attack — and therefore why strong passphrases and WPA3 matter.

## Difficulty

Intermediate. You should be comfortable with Wireshark display filters and the material in [[Inspect-Own-Access-Point]] and [[WPA2-Personal]].

## Learning Outcomes

After completing this lab you will be able to:

- Distinguish management, control, and data frames by their frame control values.
- Describe the client join sequence: beacon → probe request/response → authentication → association → four-way handshake.
- Identify the four EAPOL-key messages and name their key fields (nonce, MIC, replay counter, key descriptor).
- Explain the role of the PMK, PTK, ANonce, SNonce, and MIC in the handshake.
- Explain why a captured handshake is sensitive and how WPA3-SAE changes the picture.

## Prerequisites

- Wireshark filter practice from `01-Networking-Fundamentals/Practical-Labs/Wireshark/`.
- Understanding of symmetric encryption and hashing; see [[WPA2]], [[WPA2-Personal]], and [[WPA3-Personal]] in this domain, and `[[TLS]]` in `01-Networking-Fundamentals/` for the idea of a nonce and a MIC.
- Ubuntu 24.04 with Wireshark and TShark installed.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Wireshark | Graphical frame inspection | 4.x |
| TShark | Command-line capture analysis | 4.x |
| `aircrack-ng` (optional) | Illustrate offline dictionary risk on your own test capture only | 1.7 |
| Prepared capture | Input file `lab-wpa2-handshake.pcap` | supplied |

Install with `sudo apt install wireshark tshark aircrack-ng`.

## Lab Environment

- A prepared capture `lab-wpa2-handshake.pcap` containing only your own AP (SSID `Lab-AP-Only`, BSSID `aa:bb:cc:dd:ee:ff`) and your own test client (MAC `11:22:33:44:55:66`). The capture includes beacons, a probe exchange, open-system authentication, association, the four-way handshake, and encrypted data frames.
- If you generate the capture yourself, create it on your own AP with the dummy passphrase `Lab-Only-Password-123` and your own client. Never capture a network you do not control.
- No live radio activity is required; the lab works entirely from the file.

## Network Topology

```mermaid
sequenceDiagram
    participant AP as Your AP (aa:bb:cc:dd:ee:ff)
    participant CL as Your client (11:22:33:44:55:66)
    AP->>CL: Beacon (SSID Lab-AP-Only, RSN PSK)
    CL->>AP: Probe Request
    AP->>CL: Probe Response
    CL->>AP: Authentication Request (open system)
    AP->>CL: Authentication Response
    CL->>AP: Association Request
    AP->>CL: Association Response
    AP->>CL: EAPOL Key 1/4 (ANonce)
    CL->>AP: EAPOL Key 2/4 (SNonce, MIC)
    AP->>CL: EAPOL Key 3/4 (GTK, MIC)
    CL->>AP: EAPOL Key 4/4 (MIC)
    AP->>CL: Encrypted data frames
```

The diagram shows the full join sequence. Everything before the four-way handshake is in the clear (that is why you can read SSID and security mode); the handshake itself exchanges nonces and proofs but never the password; data frames after it are encrypted with keys derived from the password.

## IP Addressing Plan

The capture's management and EAPOL frames are Layer 2 and need no IP. After association, the client obtains an address from your AP's DHCP server. Use private ranges only:

| Device | Interface | IP address | Purpose |
|---|---|---|---|
| Your AP | LAN | 192.168.56.1 | DHCP server and gateway |
| Your client | wireless | 192.168.56.101 | WPA2-associated test client |
| DHCP pool | LAN | 192.168.56.100–192.168.56.150 | Test clients only |
| Management VM | host-only | 192.168.56.10 | Optional analysis machine |

Encrypted data frames in the capture will show these addresses only if you can decrypt them; the EAPOL frames themselves carry no IP payload.

## Safety Requirements

> [!warning]+ Capture hygiene
>
> Only analyse a capture from your own hardware. Do not attempt to crack, recover, or share any real person's password. The optional dictionary step uses a self-made word list containing only your own test passphrase. Never distribute a capture that includes identifying MAC addresses from equipment you do not own.

- Do not inject frames or use deauthentication to "make" a client re-handshake on any live network. The prepared capture already contains a handshake.
- If you must generate your own capture, do so from your own AP and client with the dummy credentials above, in an isolated test setup.
- Keep the capture file local; do not upload it to public analysis services.
- No regulatory-channel concerns apply because no radio is used, but if you generate the capture yourself, set the correct regulatory domain first as in [[Identify-Wireless-Channels-Lab]].

## Initial Configuration

1. Place `lab-wpa2-handshake.pcap` in a working directory, for example:

```bash
mkdir -p ~/wireless-lab
cd ~/wireless-lab
# Place the supplied file here, then confirm it is readable
ls -l lab-wpa2-handshake.pcap
```

Purpose: create and inspect the workspace. `ls -l` confirms the file exists and its size. Errors: `No such file or directory` means the file was not copied; fix the path.

2. Get a quick summary with TShark before opening the GUI.

```bash
tshark -r lab-wpa2-handshake.pcap -q -z io,phs
```

Purpose: print hierarchical protocol statistics so you can see which frame types are present. Flags: `-r` reads the file; `-q` suppresses per-packet output; `-z io,phs` requests the Protocol Hierarchy Statistics. Expected output: a tree showing `wlan`, `wlan_mgt`, `eapol`, and possibly `ip`/`udp` branches. Verification: you should see `eapol` with a small packet count (typically four).

## Step-by-Step Procedure

1. Open the capture in Wireshark. In the display filter bar enter the beacon filter and press Enter:

```text
wlan.fc.type_subtype == 0x08
```

Purpose: show only beacon frames. Expected result: a handful of beacons from `Lab-AP-Only`. Select one and expand `IEEE 802.11 wireless LAN management frame → Tagged parameters` to read the SSID and RSN element, confirming `Authentication suites: PSK`.

2. Filter the probe exchange:

```text
wlan.fc.type_subtype == 0x04 || wlan.fc.type_subtype == 0x05
```

Purpose: show probe requests (subtype 4) and probe responses (subtype 5). Observe the client asking for `Lab-AP-Only` and the AP answering. Note that probe requests reveal the SSIDs a client is looking for — a privacy consideration.

3. Filter authentication and association frames:

```text
wlan.fc.type_subtype == 0x0b || wlan.fc.type_subtype == 0x0c || wlan.fc.type_subtype == 0x00 || wlan.fc.type_subtype == 0x01
```

Purpose: show authentication (0x0b/0x0c) and association request/response (0x00/0x01) frames. Because WPA2-Personal uses open-system authentication, the authentication exchange carries no credential checking; the real proof comes later in the handshake.

4. Filter the four-way handshake:

```text
eapol
```

Purpose: show only EAPOL-key frames. You should see exactly four messages. Click each in turn and expand `Extensible Authentication Protocol → Key` (or `802.1X Authentication`) to read fields. For message 1, note the ANonce (authenticator nonce); for message 2, note the SNonce (supplicant nonce) and that a MIC (Message Integrity Code) is present; message 3 carries the ANonce again plus the GTK (Group Temporal Key, used for broadcast/multicast) and a MIC; message 4 is a short acknowledgement with a MIC.

5. Use TShark to list EAPOL messages with key fields in one command:

```bash
tshark -r lab-wpa2-handshake.pcap -Y eapol \
  -T fields -e frame.number -e eapol.keydes.type \
  -e wlan.rsn.nonce -e eapol.keydes.mic \
  -e eapol.keydes.key_info
```

Purpose: extract a compact report. Flags: `-Y eapol` applies a display filter; `-T fields` prints selected columns; `-e` names each field (frame number, key descriptor type, nonce, MIC, key information bits). Expected output: four rows, one per handshake message; values will be hex strings. Illustrative output:

```text
42  1  a1b2c3...  (none)  0x0008
44  1  d4e5f6...  9a8b7c...  0x0108
46  1  a1b2c3...  1c2d3e...  0x0208
48  1  (none)     7f8e9d...  0x0308
```

The `key_info` bits distinguish the four messages (message 1 has no MIC and no install flag; message 2 has MIC; message 3 sets the install and ACK bits; message 4 has MIC only).

6. (Optional, defensive awareness) Demonstrate why the capture is sensitive by running a dictionary check against your own test passphrase using a tiny word list you create yourself:

```bash
printf 'Lab-Only-Password-123\nwrongpass\n' > own-wordlist.txt
aircrack-ng -a 2 -w own-wordlist.txt -b aa:bb:cc:dd:ee:ff lab-wpa2-handshake.pcap
```

Purpose: show that the handshake plus a guessed passphrase can be verified offline. Flags: `-a 2` selects WPA2 mode; `-w` supplies the word list; `-b` filters by your AP's BSSID. Privileges: none for file-based cracking. Expected output: `1 handshake found`, then `KEY FOUND! [ Lab-Only-Password-123 ]` if the passphrase is in the list. If not found, `Passphrase not in dictionary`. This is why a captured handshake must be protected and why strong passphrases matter. Never run this against a third party's capture.

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `tshark -r file -q -z io,phs` | Protocol hierarchy summary | `-r`, `-q`, `-z io,phs` | none | protocol tree | `file not found` → check path |
| `tshark -r file -Y eapol -T fields -e ...` | Extract EAPOL fields | `-Y`, `-T`, `-e` | none | four rows | empty → wrong filter |
| Wireshark filter `wlan.fc.type_subtype == 0x08` | Show beacons only | — | none | beacon rows | syntax error → check `==` |
| Wireshark filter `eapol` | Show handshake frames | — | none | four frames | empty → capture has no handshake |
| `aircrack-ng -a 2 -w list -b BSSID file` | Illustrate offline dictionary risk | `-a`, `-w`, `-b` | none | `KEY FOUND!` or not | no handshake → capture incomplete |

## Scripts

A short Python script using standard-library `subprocess` plus TShark can summarise the handshake count from the capture. It does not crack anything:

```python
#!/usr/bin/env python3
"""Count EAPOL handshake messages in a prepared own-AP capture."""
import subprocess

CAPTURE = "lab-wpa2-handshake.pcap"
result = subprocess.run(
    ["tshark", "-r", CAPTURE, "-Y", "eapol", "-T", "fields", "-e", "frame.number"],
    capture_output=True, text=True, check=True,
)
frames = [line for line in result.stdout.splitlines() if line.strip()]
print(f"EAPOL messages found: {len(frames)}")
print("Frame numbers:", ", ".join(frames))
```

Explanation: `subprocess.run` executes TShark with the same flags used manually; `capture_output=True` collects stdout/stderr; `text=True` decodes bytes to text; `check=True` raises an error if TShark fails; the script then counts lines. Expected output (illustrative): `EAPOL messages found: 4` followed by frame numbers. Run with `python3 summarize_handshake.py` from the working directory.

## Expected Output

Your analysis should produce these conclusions:

| Item | Expected observation |
|---|---|
| Beacon SSID | `Lab-AP-Only` |
| RSN authentication suite | PSK (WPA2-Personal) |
| Probe request | Client asks for `Lab-AP-Only` |
| Authentication | Open system, no credential check |
| Association | AP replies with status success |
| EAPOL messages | Exactly four, in order 1/4 → 4/4 |
| Message 1 | Contains ANonce, no MIC |
| Message 2 | Contains SNonce and MIC |
| Message 3 | Contains ANonce, GTK, MIC, install bit |
| Message 4 | Contains MIC only, confirms installation |
| Data frames | Encrypted (protected) after handshake |

The critical insight: the password never appears on the air. It is turned into a PMK (Pairwise Master Key), which together with the nonces and MAC addresses derives the PTK (Pairwise Transient Key) used to encrypt data. An attacker who records the handshake can test guessed passwords offline, so a weak passphrase is the real weakness; WPA3-SAE (Simultaneous Authentication of Equals) resists this offline guessing; see [[WPA3-Personal]].

## Packet-Level Explanation

The four-way handshake fields and their meaning:

| Field | Present in | Purpose |
|---|---|---|
| ANonce | Messages 1 and 3 | Random number from the authenticator (AP) |
| SNonce | Message 2 | Random number from the supplicant (client) |
| MIC | Messages 2, 3, 4 | Integrity check proving the sender holds the correct PMK |
| Replay counter | All messages | Incrementing value to detect replayed frames |
| Key descriptor version | All messages | 1 = WPA (TKIP), 2 = WPA2 (CCMP/AES) |
| GTK | Message 3 | Group key for broadcast/multicast traffic |
| Install / ACK bits | Key information field | Signal when keys should be installed |

The sequence, in order: the AP sends its ANonce (message 1); the client combines ANonce, its own SNonce, and the MAC addresses with the PMK to derive the PTK, then sends SNonce plus a MIC over the first part of the handshake (message 2); the AP derives the same PTK, verifies the MIC, and sends the GTK with its own MIC (message 3); the client installs the keys and acknowledges (message 4). Normal behaviour is exactly four messages; abnormal behaviour would be a missing message, a mismatched MIC (wrong passphrase or an attack), or a replay counter going backwards. Defenders detect rogue APs and evil twins by watching for beacons with a known SSID but a different BSSID, and for handshakes that fail repeatedly; see [[Evil-Twin-Attacks]] and [[Rogue-AP-Detection]].

## Security Analysis

A captured WPA2-Personal handshake is a legitimate sensitive artefact: it enables offline password guessing. That is a property of the design, not a bug, but it means two defensive rules follow. First, use a long, random passphrase so guessing is infeasible. Second, protect your captures. WPA3-Personal replaces PSK with SAE, which uses a password-authenticated key exchange so that an attacker cannot test guesses offline from a single handshake; see [[WPA3]]. Enterprise WPA2/WPA3 with 802.1X avoids shared passphrases entirely; see [[Enterprise-Wi-Fi-Authentication]].

Limitations of this lab: the prepared capture uses your own dummy passphrase; real networks may use enterprise authentication, where no four-way handshake between a PSK and an AP occurs in the same form. Also, deauthentication to force a handshake is out of scope here and must never be used on live networks.

## Verification

- [ ] The capture contains beacons for SSID `Lab-AP-Only` only from your own BSSID.
- [ ] The RSN element reports PSK (WPA2-Personal).
- [ ] `eapol` filter shows exactly four handshake messages in order.
- [ ] You can identify ANonce in message 1 and MIC in messages 2, 3, and 4.
- [ ] You can explain why the password never appears in the capture.
- [ ] The optional dictionary step used only your own word list and test passphrase.
- [ ] No live radio activity was generated during the lab.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `eapol` filter shows zero frames | Capture made before client associated | Use the supplied prepared capture instead |
| Only two handshake frames | Capture truncated or client left early | Re-open the complete supplied capture |
| Cannot read MIC field in GUI | Wrong protocol tree expanded | Expand `802.1X Authentication → Key`, then look for MIC |
| `aircrack-ng` finds no handshake | Wrong BSSID supplied | Use `-b aa:bb:cc:dd:ee:ff` |
| Wireshark shows many SSIDs | Capture includes other APs | Ignore all but your own; analyse nothing else |

## Cleanup

1. Delete the optional word list because it contains your test passphrase: `rm own-wordlist.txt`.
2. Archive or delete `lab-wpa2-handshake.pcap` if it is no longer needed. Because it is from your own AP, keeping it locally is safe, but do not share it.
3. Close Wireshark and TShark sessions. No radio configuration was changed, so there is no adapter cleanup; if you generated the capture yourself, restore managed mode as described in [[Inspect-Own-Access-Point]].

## Questions

1. Why are authentication and association frames readable in the capture while data frames are encrypted?
2. Name the four EAPOL messages and state which nonce and which MIC each contains.
3. How do ANonce, SNonce, and the MAC addresses combine to produce the PTK? What extra secret is required?
4. Why does capturing a WPA2 handshake enable offline guessing but capturing a WPA3-SAE exchange not (in the same way)?
5. What defensive action should an administrator take after discovering that a handshake capture of their corporate SSID has leaked?

## References

- [IEEE 802.11-2020 Standard — Part 11: Wireless LAN MAC and PHY Specifications](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, 2020. Accessed 2026-11-23.
- [IEEE 802.11i-2004 Amendment 6: Medium Access Control (MAC) Security Enhancements](https://standards.ieee.org/ieee/802.11i/3560/) — IEEE, 2004. Accessed 2026-11-23.
- [Wi-Fi Alliance: Wi-Fi Protected Access (WPA/WPA2/WPA3) overview](https://www.wi-fi.org/discover-wi-fi/security) — Wi-Fi Alliance, current. Accessed 2026-11-23.
- [Wireshark: WLAN display filter reference](https://www.wireshark.org/docs/dfref/w/wlan.html) — Wireshark, current. Accessed 2026-11-23.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark, current. Accessed 2026-11-23.
- [Aircrack-ng documentation](https://www.aircrack-ng.org/doku.php) — Aircrack-ng project, current. Accessed 2026-11-23.
