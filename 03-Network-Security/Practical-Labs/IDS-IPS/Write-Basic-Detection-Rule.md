---
title: Write a Basic Suricata Detection Rule
aliases:
  - Suricata Rule Syntax Lab
  - First Detection Rule
tags:
  - network-security
  - ids
  - suricata
  - detection-rules
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Write a Basic Suricata Detection Rule

> [!info]+ Key idea
>
> A Suricata rule is a single line that tells the engine which packets to inspect and what pattern means "alert". In this lab you write rules from scratch, explain every field, validate them, and trigger them with traffic you generate on `192.168.56.0/24`.

> [!warning]+ Isolated lab only
>
> Write and test rules only on an isolated Ubuntu VM using the private range `192.168.56.0/24`. Never capture third-party traffic and never scan public IPs. All rule targets are your own lab VMs.

## Title

Writing and Triggering Your First Suricata Rule

## Objective

Learn the structure of a Suricata rule, write three rules of increasing complexity, load them without breaking the engine, and confirm each rule fires when you generate matching lab traffic. You will also tune a rule that produces an unwanted alert.

## Difficulty

Intermediate. Requires basic rule syntax familiarity and careful attention to quoting.

## Learning Outcomes

After this lab you can:

1. Describe the three logical parts of a Suricata rule: header, options, and metadata.
2. Explain each field of a rule such as `alert tcp any any -> any any (msg:"..."; content:"..."; sid:1000001; rev:1;)`.
3. Use protocol, direction, sticky buffers, and content matches correctly.
4. Validate a rule file and reload Suricata without dropping other rules.
5. Trigger a rule deliberately and verify the alert in `fast.log` and `eve.json`.

## Prerequisites

- Completed [[Install-Suricata]] and [[Capture-Traffic-with-Suricata]].
- Working Suricata 7.x with logs under `/var/log/suricata/`.
- Understanding of [[TCP]], [[UDP]], and [[DNS]] packet fields.
- Concept of signatures from [[Network-Signature-Based-Detection]].

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Suricata | Rule engine | 7.x |
| `nano` or `vim` | Edit the local rule file | bundled |
| `curl` | Trigger HTTP rules | bundled |
| `dig` or `nslookup` | Trigger DNS rules | dnsutils 9.x |
| `jq` and `tail` | Read alerts | jq 1.6+ |
| `python3` | Generate a simple TCP payload | 3.11+ |

## Lab Environment

A single monitoring VM at `192.168.56.10` runs Suricata. A custom rule file is stored locally and referenced from the main configuration. The client at `192.168.56.20` and server at `192.168.56.30` generate only benign traffic (a page fetch, a DNS lookup, and a short TCP message). The virtual switch is internal, so nothing reaches a real network.

## Network Topology

```mermaid
flowchart LR
    CL["Lab client 192.168.56.20"] -->|"HTTP, DNS, TCP payload"| SW["Internal virtual switch (isolated)"]
    SV["Lab server 192.168.56.30"] --> SW
    SW --> MON["Monitoring VM 192.168.56.10 ens160"]
    MON --> RULE["Rule parser and matcher"]
    RULE --> HIT["Alert on matching packet fields"]
    HIT --> LOG["fast.log and eve.json"]
    LOG --> CHECK["Analyst verifies with tail and jq"]
```

Rules are evaluated for every decoded packet. Only a packet whose fields satisfy every option produces an alert.

## IP Addressing Plan

| Device | Interface | IP address | Role |
|---|---|---|---|
| Host machine | `vboxnet0` | `192.168.56.1` | Virtual gateway, no guest DHCP |
| Monitoring VM | `ens160` | `192.168.56.10` | Runs Suricata and stores rules |
| Lab client | `ens160` | `192.168.56.20` | Sends triggering traffic |
| Lab server | `ens160` | `192.168.56.30` | Receives lab traffic |
| Subnet | — | `192.168.56.0/24` | Isolated internal network only |

## Safety Requirements

- All rule testing stays inside `192.168.56.0/24`.
- Never capture third-party traffic; keep the VM network internal.
- Never scan public IPs or point rules at external addresses.
- Test new rules in detection mode only; no inline blocking in this lab.
- Use a unique SID range such as `1000000-1000999` so lab rules never collide with vendor rules.

## Initial Configuration

Create a local rule file and point the configuration at it:

```bash
sudo mkdir -p /etc/suricata/rules
sudo touch /etc/suricata/lab.rules
grep -n 'rule-files' /etc/suricata/suricata.yaml | head -5
```

`mkdir -p` creates the rules directory if missing, `touch` creates an empty lab rule file, and `grep -n` finds the `rule-files` list with line numbers. Expected output shows a line such as `rule-files:` followed by existing entries. Privileges: `sudo` because these paths are system-owned.

Add the lab file to the configuration using nano (or your editor). Under the `rule-files:` list, add a new list item:

```yaml
rule-files:
  - suricata.rules
  - /etc/suricata/lab.rules
```

The second list item is the absolute path to your file. Purpose: tell Suricata to load your rules in addition to any packaged ones. After editing, validate before running:

```bash
suricata -T -c /etc/suricata/suricata.yaml -v
```

`-T` parses the configuration and rules; `-v` prints detail. Expected output ends with a success message. An error naming `lab.rules` means a rule line is malformed; fix it and retest.

## Step-by-Step Procedure

### Rule 1: Detect any TCP packet to the lab server

Open `/etc/suricata/lab.rules` and add:

```text
alert tcp 192.168.56.20 any -> 192.168.56.30 any (msg:"LAB TCP packet from client to server"; sid:1000001; rev:1;)
```

Field-by-field explanation:

- `alert` is the action: write an alert when the rule matches. Other actions include `pass` and `drop`, covered in [[Compare-IDS-IPS-Behavior]].
- `tcp` is the protocol; only TCP packets are considered.
- `192.168.56.20 any` is the source address and port. `any` means any source port.
- `->` is the direction operator, meaning traffic flowing from source to destination.
- `192.168.56.30 any` is the destination address and port.
- The parentheses enclose the options.
- `msg:"..."` is the human-readable alert text.
- `sid:1000001` is the signature ID, a unique integer. Your lab range is `1000000+`.
- `rev:1` is the revision number; increment it each time you change the rule.
- The rule ends with `;` inside the closing parenthesis.

This rule has no `content` match, so it alerts on every TCP packet from client to server. That is noisy but useful for learning.

### Rule 2: Detect an HTTP GET method

Add a second rule:

```text
alert http any any -> any any (msg:"LAB HTTP GET method observed"; http.method; content:"GET"; sid:1000002; rev:1;)
```

New fields explained:

- `http` is a protocol keyword that tells Suricata to use the HTTP application-layer parser instead of raw TCP matching.
- `http.method` is a sticky buffer (a named area of the decoded request). After it appears, `content:"GET"` is searched inside that buffer only, not the whole packet.
- `content:"GET"` is the byte pattern to find. Content matching is case-sensitive unless you add `nocase;`.

Because the buffer is parsed from the HTTP request line, the rule fires only when Suricata recognises a real HTTP request. A random TCP packet containing the letters GET will not match.

### Rule 3: Detect a distinctive text string in any TCP payload

Add a third rule:

```text
alert tcp any any -> 192.168.56.30 any (msg:"LAB marker string in TCP payload"; content:"LAB-MARKER-2026"; sid:1000003; rev:1;)
```

Here `content` applies to the raw TCP payload because no sticky buffer was named. Field by field: `alert` plus `tcp` selects TCP packets; `any any` is any source; `-> 192.168.56.30 any` targets the lab server; `content:"LAB-MARKER-2026"` is the exact byte sequence. This demonstrates the difference between raw payload matching and buffer-specific matching.

Validate all three rules:

```bash
suricata -T -c /etc/suricata/suricata.yaml -v
```

Purpose: catch missing semicolons, duplicate SIDs, or unknown keywords. Expected output: success. A duplicate SID error means two rules share an ID; change one.

### Load the rules and start capture

```bash
sudo timeout 90 suricata -i ens160 -c /etc/suricata/suricata.yaml -v
```

`-i ens160` selects the lab interface, `-c` selects the config, and `timeout 90` bounds the run. Privileges: `sudo`. Expected output includes `Using interface ens160` and a count of loaded rules.

### Trigger each rule from the client VM

```bash
curl -sS http://192.168.56.30/ -o /dev/null
python3 -c 'import socket; s=socket.create_connection(("192.168.56.30",9999)); s.sendall(b"LAB-MARKER-2026"); s.close()'
```

The `curl` command generates a TCP connection and an HTTP GET, triggering rules 1 and 2. The Python one-liner opens a TCP socket to port 9999 on the lab server and sends the marker bytes, triggering rule 3. Purpose: produce exact packet fields for the engine to match. Expected result: no error if a listener exists on port 9999; if not, use `nc -l 9999` on the server first.

### Verify alerts

```bash
sudo tail -f /var/log/suricata/fast.log
sudo jq -r 'select(.event_type=="alert") | [.alert.signature_id,.alert.signature,.src_ip,.dest_ip] | @tsv' /var/log/suricata/eve.json | head -20
```

`tail -f` shows alerts as they are written. The `jq` filter selects alert events and prints SID, signature text, source and destination. Expected output includes your three `msg` strings with SIDs `1000001`, `1000002`, and `1000003`.

### Tune a noisy rule

Rule 1 alerts on every TCP packet. To reduce noise, edit it to match only SYN packets from the client:

```text
alert tcp 192.168.56.20 any -> 192.168.56.30 any (msg:"LAB TCP SYN from client to server"; flags:S; sid:1000001; rev:2;)
```

`flags:S` matches packets with only the SYN flag set, i.e. connection attempts. Increment `rev` to `2` because the rule changed. Re-run `suricata -T` and the capture, then confirm the alert count drops. Purpose: learn that tuning means making the rule more specific without losing detection value.

## Commands

Key commands: `suricata -T -c /etc/suricata/suricata.yaml -v` (validate rules), `sudo timeout 90 suricata -i ens160 -c ...` (bounded capture), `sudo tail -f /var/log/suricata/fast.log` (watch alerts), and the `jq` alert query above. All live capture needs `sudo`; validation does not. `timeout` prevents an unattended capture.

## Scripts

A helper that validates and shows only your lab alerts:

```bash
#!/usr/bin/env bash
# Purpose: validate config and print lab-range alerts only.
set -euo pipefail
CONF=/etc/suricata/suricata.yaml
EVE=/var/log/suricata/eve.json
suricata -T -c "$CONF" -v | tail -3
sudo jq -r 'select(.event_type=="alert" and (.src_ip|startswith("192.168.56."))) | [.alert.signature_id,.alert.signature,.src_ip,.dest_ip] | @tsv' "$EVE" | head -20
```

`set -euo pipefail` halts on errors. The `jq` condition `startswith("192.168.56.")` ensures only lab traffic is displayed, which is a simple safety habit. Run with `bash check-lab-alerts.sh`. Expected output is a validation success line followed by alert rows for your SIDs. If nothing prints, confirm rules loaded and traffic was generated during capture.

## Expected Output

Illustrative `fast.log` lines (Suricata 7.x):

```text
11/23/2026-10:15:02.123456  [**] [1:1000002:1] LAB HTTP GET method observed [**] [Classification: (null)] [Priority: 3] {TCP} 192.168.56.20:52344 -> 192.168.56.30:80
11/23/2026-10:15:02.456789  [**] [1:1000003:1] LAB marker string in TCP payload [**] [Classification: (null)] [Priority: 3] {TCP} 192.168.56.20:52346 -> 192.168.56.30:9999
```

These lines are invented examples. Format can vary slightly by version. The important evidence is the SID, the `msg` text, and the private-range addresses.

## Packet-Level Explanation

Each alert is tied to specific decoded fields. For rule 1, the IPv4 header source `192.168.56.20` and destination `192.168.56.30` plus IP protocol 6 and the TCP header SYN flag trigger the match. If the source were `192.168.56.21`, the rule would not fire. For rule 2, the engine first recognises the TCP payload as HTTP, extracts the request line `GET / HTTP/1.1`, and places the verb in `http.method`; the content `GET` matches there. If the client sent `POST`, no alert occurs. For rule 3, the raw TCP payload bytes `LAB-MARKER-2026` match the content buffer; a single changed character breaks the match. This is why rules must be written against fields the decoder actually produces, as explained in the packet analysis labs in `Practical-Labs/Packet-Analysis/`.

## Security Analysis

Rules are detection logic, and bad logic has consequences. A rule that is too broad, such as rule 1 before tuning, floods analysts with noise and hides real events. A rule that is too narrow misses variations an attacker can trivially make, for example changing the marker string. Good practice is to start specific, validate syntax, test against benign lab traffic, then widen carefully. Duplicate SIDs can cause one rule to be silently skipped, so keep a local registry. Never copy untrusted rule packs: a malicious rule could match all traffic or be crafted to exfiltrate data through alert content. Detection engineering is an iterative discipline; see [[Detection-Engineering]] and [[IDS-False-Positives]].

## Verification

You have succeeded when:

- `suricata -T` reports a clean parse after each rule edit.
- Each of the three SIDs appears in `fast.log` or `eve.json` after its trigger command.
- Alerts show source and destination inside `192.168.56.0/24` only.
- After tuning, rule 1 fires only on SYN packets.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Error parsing signature` | Missing semicolon or quote | Count semicolons and retest with `-T` |
| Duplicate SID error | Two rules share a SID | Change one SID and bump `rev` |
| Rule loads but never fires | Wrong protocol or buffer | Use `-v` and check decoder output |
| `http.method` never matches | Traffic not recognised as HTTP | Confirm `curl` used `http://` and port 80 |
| Python one-liner connection refused | No listener on port 9999 | Start `nc -l 9999` on the server VM |

## Cleanup

When finished, stop capture and optionally disable the custom rules so later labs start clean:

```bash
sudo pkill suricata || true
sudo sed -i '/lab.rules/d' /etc/suricata/suricata.yaml
sudo truncate -s 0 /var/log/suricata/fast.log
```

`pkill` stops the engine. `sed -i '/lab.rules/d'` removes the line that loads your rule file; keep a backup copy of your rules in `~/suricata-lab/` first if you want them later. `truncate` empties alerts. Do not delete the system rule directory.

## Questions

1. What is the role of the `sid` and why must it be unique?
2. How does a sticky buffer such as `http.method` differ from raw `content` matching?
3. Why did you increment `rev` when tuning rule 1?
4. What would happen if you replaced `->` with `<>` in a rule?
5. How can you tell from an alert which packet field triggered it?

## References

- [Suricata Rules Documentation](https://docs.suricata.io/en/latest/rules/index.html) — Open Information Security Foundation, current (7.x). Accessed 2026-11-23.
- [Suricata Rule Writing Guide](https://docs.suricata.io/en/latest/rules/payload-keywords.html) — Open Information Security Foundation, current. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/) — Zeek Project, current (6.x). Accessed 2026-11-23.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation, current. Accessed 2026-11-23.
