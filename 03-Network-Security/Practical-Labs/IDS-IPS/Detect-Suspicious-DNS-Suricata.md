---
title: Detect Suspicious DNS with Suricata
aliases:
  - Suricata DNS Detection Lab
  - Suspicious DNS Query Rules
tags:
  - network-security
  - ids
  - dns
  - suricata
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Detect Suspicious DNS with Suricata

> [!info]+ Key idea
>
> DNS queries reveal a lot about intent: long random names, unusual record types, and repeated lookups can indicate tunnelling or command-and-control activity. In this lab you write DNS-aware Suricata rules, trigger them with lab-only queries, and inspect the decoded query buffer that caused each alert.

> [!warning]+ Isolated lab only
>
> Run everything on an isolated Ubuntu VM using the private range `192.168.56.0/24`. Never capture third-party traffic and never scan public IPs. The DNS server is a lab VM you control; use fake names such as `tunnel-test.lab.internal`, not real domains.

## Title

Detecting Suspicious DNS Queries with Suricata DNS Rules

## Objective

Use Suricata's DNS application parser to detect suspicious query patterns in lab traffic. You will write rules against `dns.query`, trigger them with `dig`, read alerts in `fast.log`, and query DNS events in `eve.json` with `jq`.

## Difficulty

Intermediate. Builds directly on [[Write-Basic-Detection-Rule]].

## Learning Outcomes

After this lab you can:

1. Explain how Suricata decodes DNS and which fields become rule buffers.
2. Write a rule using `dns.query` and a distinctive content pattern.
3. Detect an unusually long query name as a simple anomaly signal.
4. Interpret DNS records in `eve.json`, including query name, record type, and answers.
5. Explain why this is a detection technique, not proof of malicious intent.

## Prerequisites

- Working Suricata 7.x from [[Install-Suricata]].
- Custom rule file `/etc/suricata/lab.rules` from [[Write-Basic-Detection-Rule]].
- A lab DNS service on `192.168.56.30`, or permission to run a local resolver on the monitoring VM.
- Knowledge of [[DNS]] message format from `01-Networking-Fundamentals/`.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Suricata | DNS-aware detection engine | 7.x |
| `dig` | Generate controlled DNS queries | dnsutils 9.x |
| `jq` | Query DNS events in eve.json | 1.6+ |
| `tail` | Follow fast.log | coreutils |
| Python 3 | Generate a long random subdomain | 3.11+ |
| `dnsmasq` (optional) | Lab-only DNS responder | 2.90 |

## Lab Environment

The monitoring VM at `192.168.56.10` runs Suricata on `ens160`. A lab DNS responder at `192.168.56.30` listens on UDP port 53. The client at `192.168.56.20` sends queries with `dig` using `@192.168.56.30`, so no external resolver is contacted. The network is a fully isolated internal virtual switch.

## Network Topology

```mermaid
flowchart LR
    CL["Lab client 192.168.56.20"] -->|"UDP 53 DNS query"| SW["Internal virtual switch (isolated)"]
    SW --> MON["Monitoring VM 192.168.56.10 ens160"]
    SW --> DNS["Lab DNS server 192.168.56.30"]
    MON --> DEC["DNS decoder parses question section"]
    DEC --> BUF["dns.query sticky buffer"]
    BUF --> RULE["Rule content match"]
    RULE --> ALERT["fast.log and eve.json dns records"]
```

The monitoring VM sees the query because the virtual switch is shared. It does not need to be the DNS server; it only observes the packet.

## IP Addressing Plan

| Device | Interface | IP address | Role |
|---|---|---|---|
| Host machine | `vboxnet0` | `192.168.56.1` | Virtual gateway, no guest DHCP |
| Monitoring VM | `ens160` | `192.168.56.10` | Runs Suricata and inspects DNS |
| Lab client | `ens160` | `192.168.56.20` | Sends controlled DNS queries |
| Lab DNS server | `ens160` | `192.168.56.30` | Answers for `lab.internal` zone |
| DNS port | — | UDP 53 | Internal lab resolver only |
| Subnet | — | `192.168.56.0/24` | Isolated internal network only |

## Safety Requirements

- Use only `192.168.56.0/24`; the DNS server address must be `192.168.56.30`.
- Never capture third-party traffic and never scan public IPs.
- Do not point `dig` at a real resolver; always specify `@192.168.56.30`.
- Query names must be fictional (`lab.internal`) and contain no real data.
- Keep queries low-volume so the lab resolver is not overloaded.

## Initial Configuration

Start a minimal lab DNS responder on the server VM if one is not already running:

```bash
sudo apt install dnsmasq -y
sudo mkdir -p /etc/dnsmasq.d
echo 'address=/.lab.internal/192.168.56.30' | sudo tee /etc/dnsmasq.d/lab.conf
sudo systemctl restart dnsmasq
```

`apt install` adds the responder; `echo ... | tee` writes a wildcard mapping so any `*.lab.internal` name resolves to the lab server; `systemctl restart` applies it. Privileges: `sudo`. Expected output: no error on restart. Verification from the client: `dig @192.168.56.30 test.lab.internal +short` should return `192.168.56.30`. If it times out, check that UDP 53 is not blocked by a host firewall.

Ensure the Suricata config watches DNS events, then validate:

```bash
grep -n 'dns' /etc/suricata/suricata.yaml | head -10
suricata -T -c /etc/suricata/suricata.yaml -v
```

The `grep` confirms the DNS parser is enabled in the config; `-T` validates. Expected output includes DNS-related config lines and a success message.

## Step-by-Step Procedure

### Rule 1: Detect a named indicator

Add this rule to `/etc/suricata/lab.rules`:

```text
alert dns any any -> any any (msg:"LAB Suspicious DNS query for tunnel marker"; dns.query; content:"tunnel-test.lab.internal"; nocase; sid:1000101; rev:1;)
```

Field-by-field explanation:

- `alert` means produce an alert.
- `dns` selects decoded DNS traffic, which Suricata recognises on UDP and TCP port 53.
- `any any -> any any` matches any source address and port to any destination address and port. In this lab the only DNS server is `192.168.56.30`.
- `msg:"..."` labels the alert.
- `dns.query` is a sticky buffer containing the fully qualified domain name from the question section, normalised to lowercase by the parser.
- `content:"tunnel-test.lab.internal"` is the exact byte pattern searched inside that buffer.
- `nocase` makes the content match case-insensitive, which is harmless here because the buffer is already lowercase but useful for robustness.
- `sid:1000101` is the unique signature ID in your lab range.
- `rev:1` is the first revision.

This is the canonical form for DNS detection: `alert dns any any -> any any (msg:"..."; dns.query; content:"..."; sid:1000001; rev:1;)`.

### Rule 2: Detect an unusually long query name

DNS tunnelling often encodes data in long subdomains. Add:

```text
alert dns any any -> any any (msg:"LAB DNS query name longer than 40 bytes"; dns.query; bsize:>40; sid:1000102; rev:1;)
```

`bsize:>40` tests the size of the buffer in bytes, so any query name longer than forty characters matches. Purpose: a simple anomaly detector. Limitation: legitimate names can be long, so expect false positives; see [[Anomaly-Based-Detection]].

### Rule 3: Detect a non-standard record type (optional)

Some tunnels abuse rare record types. Add:

```text
alert dns any any -> any any (msg:"LAB DNS TXT query observed"; dns.opcode:0; dns.query; content:"txt-record-test.lab.internal"; sid:1000103; rev:1;)
```

`dns.opcode:0` restricts the match to a standard query. The content matches the fictional name. Purpose: show that multiple DNS buffers and keywords can be combined.

Validate all rules:

```bash
suricata -T -c /etc/suricata/suricata.yaml -v
```

Expected: a clean parse. If `bsize` is reported unknown, your Suricata is older than 7.x; check with `suricata --build-info`.

### Start a bounded capture

```bash
sudo timeout 120 suricata -i ens160 -c /etc/suricata/suricata.yaml -v
```

Purpose: watch the lab interface for two minutes. Privileges: `sudo`. Expected output includes `Using interface ens160`.

### Trigger the rules from the client VM

```bash
dig @192.168.56.30 tunnel-test.lab.internal +short
LONG=$(python3 -c 'print("a"*45 + ".lab.internal")')
dig @192.168.56.30 "$LONG" +short
dig @192.168.56.30 TXT txt-record-test.lab.internal +short
```

`dig @192.168.56.30` forces the lab resolver; `+short` prints only the answer. The Python command builds a 45-character label, making the query name longer than forty bytes to trigger rule 2. Expected output is `192.168.56.30` for the first two and the TXT answer for the third. If you see `connection timed out`, the lab resolver is not listening.

### Read alerts and DNS events

```bash
sudo tail -f /var/log/suricata/fast.log
sudo jq -r 'select(.event_type=="dns") | [.dns.query,.dns.qtype,.dns.rcode,.src_ip,.dest_ip] | @tsv' /var/log/suricata/eve.json | head -20
```

`tail -f` shows alerts as they appear. The `jq` filter selects DNS events and prints query name, query type number, response code, and endpoints. Query type 1 is A, 16 is TXT; response code 0 means no error. Purpose: connect the raw query to the decoded record.

## Commands

Essential commands: `suricata -T -c /etc/suricata/suricata.yaml -v` (validate), `sudo timeout 120 suricata -i ens160 -c ...` (capture), `dig @192.168.56.30 <name> +short` (trigger), `sudo tail -f /var/log/suricata/fast.log` (alerts), and the `jq` DNS query above. Live capture needs `sudo`; validation, `dig`, and `jq` on a readable file do not. `timeout` is the safety bound.

## Scripts

A script that generates a long random-looking name and then prints only lab DNS alerts:

```bash
#!/usr/bin/env bash
# Purpose: trigger DNS rules safely and show resulting lab alerts.
set -euo pipefail
RES=192.168.56.30
EVE=/var/log/suricata/eve.json
LONG=$(python3 -c 'import random,string; print("".join(random.choice(string.ascii_lowercase) for _ in range(48)) + ".lab.internal")')
dig @"$RES" tunnel-test.lab.internal +short
dig @"$RES" "$LONG" +short
sleep 2
sudo jq -r 'select(.event_type=="alert" and .alert.signature_id>=1000100) | [.alert.signature_id,.alert.signature,.dns.query] | @tsv' "$EVE" | head -20
```

`random.choice` builds a 48-character label to exceed the 40-byte threshold; the name stays fictional and lab-only. `sleep 2` gives the engine time to write events. The `jq` filter shows only your lab SIDs. Run with `bash trigger-dns.sh` while Suricata is capturing. Expected output is resolver answers followed by alert rows. If no alerts appear, confirm the rules loaded and the capture window was open.

## Expected Output

Illustrative `fast.log` line (Suricata 7.x):

```text
11/23/2026-10:30:11.654321  [**] [1:1000101:1] LAB Suspicious DNS query for tunnel marker [**] [Classification: (null)] [Priority: 3] {UDP} 192.168.56.20:41234 -> 192.168.56.30:53
```

Illustrative `jq` DNS record:

```text
tunnel-test.lab.internal   1   0   192.168.56.20   192.168.56.30
```

Both are invented examples. The alert matters more than the exact timestamp. A rule that fires on the long name confirms that `bsize` works as expected.

## Packet-Level Explanation

A DNS query is a UDP datagram with destination port 53. Inside the DNS message, the question section contains the QNAME encoded as length-prefixed labels, for example `0b tunnel-test 0b lab 7 internal 00`. Suricata's DNS parser reads this section and places the reconstructed name into `dns.query`. Rule 1 matches the bytes `tunnel-test.lab.internal` in that buffer. Rule 2 matches on buffer length: the 45-character label plus `.lab.internal` exceeds forty bytes, so `bsize:>40` succeeds. Rule 3 additionally checks the opcode field, which occupies the high bits of the DNS header flags and is zero for a standard query. No other packet field is inspected for these rules; if the query arrived on a non-standard port, the parser might not recognise it and no alert would fire. That is an important limitation to test in [[Intrusion-Detection-Evasion-Fundamentals]].

## Security Analysis

Suspicious DNS detection is a signal, not a verdict. Long names appear in legitimate content delivery and anti-spam systems, and TXT records are used for SPF and domain verification. A single alert should be correlated with other evidence such as query frequency, destinations, and host process data; see [[DNS-Tunneling]] and [[Alert-Correlation]]. In this lab the queries are deliberately artificial so the rules have a clear ground truth. Defensive follow-up in a real network would include restricting resolvers, logging all DNS, and investigating the originating host. Because the lab resolver is local, no real domain owner is affected.

## Verification

You have succeeded when:

- `suricata -T` accepts all three DNS rules.
- Each `dig` command triggers the expected SID in `fast.log`.
- `eve.json` contains `dns` events whose `dns.query` matches the names you sent.
- All addresses in alerts stay inside `192.168.56.0/24`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `dig` times out | dnsmasq not listening | Restart it and check UDP 53 locally |
| Rule 1 never fires | Name not in `dns.query` | Confirm `dig` used the exact fictional name |
| Rule 2 never fires | Name too short | Increase label length above 40 bytes |
| `bsize` unknown keyword | Suricata older than 7 | Check `--build-info` and upgrade |
| Alerts show external IP | Wrong resolver used | Always pass `@192.168.56.30` to `dig` |

## Cleanup

Stop capture and remove the temporary DNS configuration:

```bash
sudo pkill suricata || true
sudo rm -f /etc/dnsmasq.d/lab.conf
sudo systemctl restart dnsmasq
sudo truncate -s 0 /var/log/suricata/fast.log
```

`pkill` ends the engine, `rm` removes only the lab DNS mapping, and `restart` reloads the resolver. Empty the alert log so later labs start clean. Keep your rule file in `~/suricata-lab/` if you want to reuse it.

## Questions

1. Why does the rule use `dns.query` instead of plain `content` on the whole packet?
2. What does `bsize:>40` measure, and why can it create false positives?
3. How does `nocase` affect matching when `dns.query` is already lowercase?
4. What DNS field does `dns.opcode:0` check, and what does zero mean?
5. Why is one suspicious DNS alert not sufficient evidence of an attack?

## References

- [Suricata DNS Keywords Documentation](https://docs.suricata.io/en/latest/rules/dns-keywords.html) — Open Information Security Foundation, current (7.x). Accessed 2026-11-23.
- [RFC 1035: Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
- [RFC 1034: Domain Names — Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, 1987. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [Zeek DNS Log Documentation](https://docs.zeek.org/en/master/logs/dns.html) — Zeek Project, current. Accessed 2026-11-23.
- [Suricata Eve JSON Output](https://docs.suricata.io/en/latest/output/eve/eve-json-output.html) — Open Information Security Foundation, current. Accessed 2026-11-23.
