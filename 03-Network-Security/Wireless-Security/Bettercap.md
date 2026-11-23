---
title: Bettercap
aliases:
  - Bettercap Framework
  - Bettercap Defensive Recon
  - Bettercap Caplets
tags:
  - wireless-security
  - tool
  - bettercap
  - reconnaissance
  - detection
type: tool
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Bettercap

> [!info]+ Key idea
>
> Bettercap is a modular network attack and reconnaissance framework. In this module it is studied defensively: understand the reconnaissance an attacker would perform on your own lab, then verify that your detection controls ([[Wireless-Intrusion-Detection]], [[Rogue-AP-Detection]], NAC) notice it. Only passive discovery modules are demonstrated; hostile modules are described as threats to detect, not as procedures to run.

> [!warning]+ Strict scope and deliberate omissions
>
> Use Bettercap only against hardware, networks, and SSIDs you own, in an isolated lab. This note intentionally does not provide commands for deauthentication, ARP spoofing, DNS spoofing, HTTPS interception, or credential capture. Those modules are named only so you can detect them. Never point Bettercap at third-party networks or devices.

## Purpose and authorized use

Bettercap provides modules for network discovery, wireless reconnaissance, traffic interception, and credential testing in one framework. Its flexibility is exactly why it matters to defenders: the same reconnaissance steps an attacker uses leave observable traces that a well-instrumented network can detect.

Defensive uses in this module:

- Learn what an attacker can learn from passive reconnaissance of your own lab (SSIDs, clients, MAC addresses, vendors).
- Confirm that your [[Wireless-Monitoring]] and WIDS see unexpected scanning or rogue activity.
- Understand the mechanisms behind attacks described in [[Wireless-Reconnaissance]], [[Rogue-Access-Points]], and [[Evil-Twin-Attacks]] so you can design detection for them.
- Produce evidence for [[Wireless-Security-Auditing]] about what is visible from your own RF space.

## Architecture

```mermaid
flowchart TB
    CLI["Interactive shell / command line"] --> Core["Bettercap core and event bus"]
    Cap["Caplet scripts"] --> Core
    Core --> Modules["Module registry"]
    Modules --> Net["net.recon: hosts on the local network"]
    Modules --> Wifi["wifi.recon: APs and clients on the air"]
    Modules --> Events["events: stream of discovered objects"]
    Modules --> Off["Offensive modules (named only, not demonstrated)"]
    Wifi --> NIC["Wi-Fi adapter (monitor mode for wireless recon)"]
    Net --> ETH["Network interface"]
    Events --> UI["Terminal view / log"]
    Events --> SIEM["Optional export to monitoring pipeline"]
```

Key components:

- The core provides a command shell, an event bus, and a module registry.
- Modules perform specific tasks. This note covers the discovery modules `net.recon` and `wifi.recon`, and the `events` stream.
- Caplets are small scripts that automate a sequence of commands. They are useful for repeatable lab exercises and should be kept simple and scoped to your own hardware.
- The `events` stream emits structured records for every discovered host, AP, and client, which can be logged for analysis.

## Installation and dependencies

Assumed platform: Ubuntu 24.04 or Kali Linux.

```bash
sudo apt update
sudo apt install bettercap
```

Dependencies include `libpcap` for packet capture and, for wireless reconnaissance, a Wi-Fi adapter that supports monitor mode. If building from source, Go is required; follow the official installation guide rather than assuming a version-specific command. Verify installation:

```bash
bettercap -version
```

Confirm your adapter and regulatory domain before wireless work:

```bash
iw phy
iw dev
iw reg get
```

Look for `monitor` in the supported interface modes ([[Wireshark-for-Wireless]] for monitor-mode preparation).

## Starting Bettercap and basic commands

Start the interactive shell on a lab interface:

```bash
# Start Bettercap on the lab interface
sudo bettercap -iface wlan0
```

Inside the shell, discover available commands and modules:

```text
> help
> modules
```

`-iface` (often shortened to `-i`) selects the network interface. Use `-caplet <file>` to run a caplet at startup, `-eval <commands>` to run commands non-interactively, and `-silent` to reduce output. Confirm exact flags with `bettercap -help` on your version, because the CLI has changed between releases.

### Passive network discovery on your own lab

```text
> net.recon on
> net.show
```

`net.recon on` passively learns hosts on the local network from observed traffic and emits events. `net.show` displays the discovered hosts with IP and MAC addresses and vendor information derived from the MAC OUI (the first three bytes of the address, assigned to manufacturers). This is reconnaissance you can perform on your own lab to see what an attacker would learn.

Illustrative output:

```text
# Example output (illustrative), Bettercap net.show
┌───────────────────┬───────────────────┬────────────────┐
│ IP                │ MAC               │ Vendor         │
├───────────────────┼───────────────────┼────────────────┤
│ 192.168.56.10     │ aa:bb:cc:dd:ee:10 │ Vendor-A       │
│ 192.168.56.20     │ aa:bb:cc:dd:ee:20 │ Vendor-B       │
└───────────────────┴───────────────────┴────────────────┘
```

Interpretation: every active host in your lab is visible to passive observation, along with its hardware vendor. This is why network segmentation ([[Wireless-Network-Segmentation]]) and client isolation ([[Wireless-Client-Isolation]]) matter: they reduce what one device can see and reach.

### Passive wireless reconnaissance on your own AP

```text
> wifi.recon on
> wifi.show
```

`wifi.recon on` starts the wireless discovery module, and `wifi.show` lists observed APs and clients. This requires a compatible adapter; for the most complete view, prepare a monitor-mode interface with `airmon-ng` and start Bettercap on it (see [[Aircrack-ng]] for the monitor-mode procedure and its rollback).

Illustrative output:

```text
# Example output (illustrative), Bettercap wifi.show
┌───────────────────┬──────────┬─────────┬──────────────┐
│ BSSID             │ Channel  │ Signal  │ SSID         │
├───────────────────┼──────────┼─────────┼──────────────┤
│ aa:bb:cc:dd:ee:01 │ 6        │ -50 dBm │ Lab-Secure   │
└───────────────────┴──────────┴─────────┴──────────────┘
```

Interpretation: the tool sees your lab AP's BSSID, channel, signal, and SSID. Compare this with the authorised inventory in [[Rogue-AP-Detection]]. Remember that a single adapter hears one channel at a time, so absence from the list does not prove an AP is not there.

### Using the events stream

```text
> events.show
> events.clear
```

The event stream records discovered objects and module actions. In a lab, exporting or reviewing these events helps you understand what a reconnaissance tool leaves behind and what a detection system could alert on. Configure logging according to the official documentation for your version rather than guessing file paths.

## Caplet example: lab-only passive discovery

A caplet is a plain text file of commands. This one performs only passive discovery on your own lab interface:

```text
# lab-discovery.cap - passive discovery on your own lab only
set wifi.interface wlan0
net.recon on
wifi.recon on
sleep 15
net.show
wifi.show
events.show
```

Run it with:

```bash
sudo bettercap -iface wlan0 -caplet lab-discovery.cap
```

Explanation: the caplet sets the interface, enables passive recon modules, waits fifteen seconds for data to accumulate, then prints hosts, APs, and events. The `sleep` command is a caplet directive; confirm its availability in your version's documentation. This is the entire scope of the demonstration: no injection, no interception, no credential handling.

## Offensive modules: what defenders should detect

The following Bettercap capabilities exist but are intentionally not demonstrated, because using them against networks or devices you do not own is harmful and often illegal. They are listed so you know what to look for:

- Deauthentication and disassociation of wireless clients. Detection: WIDS alerting on management-frame floods ([[Wireless-Intrusion-Detection]]) and PMF enforcement ([[Protected-Management-Frames]]).
- ARP poisoning and man-in-the-middle positioning. Detection: Dynamic ARP Inspection, static entries for critical hosts, and ARP-anomaly alerts ([[ARP-Spoofing]] material in the wider series).
- DNS spoofing. Detection: DNS logging, DNSSEC where applicable, and monitoring for unexpected responses.
- HTTPS and HTTP interception with certificate substitution. Detection: certificate pinning, HSTS, and monitoring for unexpected certificate issuers.
- Credential capture from intercepted traffic. Detection: 802.1X with EAP-TLS so no reusable password exists ([[Strong-Wireless-Authentication]]), plus user education about [[Evil-Twin-Attacks]] and captive portals.

Understanding these mechanisms is legitimate; executing them outside a lab you own is not.

## Common errors and troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `wifi.recon` shows no APs | Adapter not in monitor mode or wrong channel | Use monitor interface; check `iw dev` |
| Permission errors | Missing privileges | Run with sudo in the lab |
| `unknown module` | Version difference | Check `modules` and official docs |
| Caplet commands rejected | Syntax changed between versions | Compare with shipped example caplets |
| Only 2.4 GHz APs visible | Adapter supports one band | Use a dual-band monitor adapter |

## Defensive use and legal limits

Bettercap is defensive here when used to learn what is observable from your own lab and to validate that detection controls notice reconnaissance. Do not use it to deauthenticate clients, spoof traffic, intercept communications, or harvest credentials. Do not aim it at neighbouring networks, public Wi-Fi, or any device you do not own. Recording MAC addresses and signal data about unrelated people can itself raise privacy concerns; keep collection within your documented lab scope and delete logs at the end of the exercise.

## Summary

Bettercap is a modular reconnaissance and interception framework studied here as an attacker-emulation and detection-validation tool. Install it on Ubuntu/Kali, start the shell on a lab interface, and use only `net.recon`, `wifi.recon`, `wifi.show`, `net.show`, and `events.show` on your own hardware, optionally automated with a passive caplet. Treat hostile modules as threats to detect through WIDS, PMF, 802.1X, and monitoring, and never run them against third parties.

## References

- [Bettercap documentation](https://www.bettercap.org/docs/) — Bettercap project, current. Accessed 2026-11-23.
- [Bettercap GitHub repository](https://github.com/bettercap/bettercap) — Bettercap project, current. Accessed 2026-11-23.
- [Aircrack-ng airmon-ng documentation](https://www.aircrack-ng.org/doku.php?id=airmon-ng) — Aircrack-ng project, current. Accessed 2026-11-23.
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
