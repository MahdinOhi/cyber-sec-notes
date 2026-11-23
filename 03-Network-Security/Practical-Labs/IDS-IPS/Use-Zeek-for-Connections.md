---
title: Use Zeek for Connection Analysis
aliases:
  - Zeek Connection Logs Lab
  - Zeek conn.log Analysis
tags:
  - network-security
  - zeek
  - network-monitoring
  - logs
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Use Zeek for Connection Analysis

> [!info]+ Key idea
>
> Zeek is not a signature matcher; it is a network analysis framework that turns packets into high-level logs describing connections, DNS, and HTTP. In this lab you run Zeek on an isolated interface and a saved pcap, then read `conn.log`, `dns.log`, and `http.log` to reconstruct what happened on `192.168.56.0/24`.

> [!warning]+ Isolated lab only
>
> Run Zeek only on an isolated Ubuntu VM using the private range `192.168.56.0/24`. Never capture third-party traffic and never scan public IPs. The only endpoints in your logs must be the lab VMs you control.

## Title

Analysing Lab Connections with Zeek Logs

## Objective

Capture live lab traffic with `zeek -i`, replay a saved pcap with `zeek -r`, and interpret the three most useful Zeek logs: `conn.log`, `dns.log`, and `http.log`. By the end you can explain each major field and describe a connection from start to finish using logs alone.

## Difficulty

Intermediate. Requires understanding of TCP and DNS basics.

## Learning Outcomes

After this lab you can:

1. Explain how Zeek differs from a signature-based IDS such as Suricata.
2. Capture live lab traffic and replay a pcap with Zeek.
3. Interpret the fields of `conn.log`, `dns.log`, and `http.log`.
4. Correlate a connection record with its DNS and HTTP records.
5. Recognise evidence of scanning or failed connections in connection logs.

## Prerequisites

- Ubuntu 24.04 VM with Zeek 6.x installed.
- Completed [[Capture-Traffic-with-Suricata]] so a lab pcap exists, or willingness to create a new one.
- Knowledge of [[TCP]], [[DNS]], and [[HTTP]] concepts.
- Concept of flow monitoring from [[Flow-Monitoring]].

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Zeek | Network analysis and log generation | 6.x |
| `tcpdump` | Create or verify the pcap | 4.99 |
| `cat`, `awk`, `jq` | Read and filter logs | jq 1.6+ |
| `zeek-cut` | Select columns from Zeek TSV logs | bundled with Zeek |
| `curl`, `dig` | Generate lab traffic | bundled / dnsutils |
| `timeout` | Bound live capture | coreutils |

## Lab Environment

A monitoring VM at `192.168.56.10` runs Zeek on interface `ens160`, attached to an internal virtual switch with a client at `192.168.56.20` and a server at `192.168.56.30`. Zeek writes its logs into a chosen working directory, keeping them separate from Suricata logs. Traffic is limited to ordinary lab activity: a few DNS lookups, HTTP requests, and one TCP connection to a closed port to show a failed connection.

## Network Topology

```mermaid
flowchart LR
    CL["Lab client 192.168.56.20"] -->|"DNS, HTTP, TCP"| SW["Internal virtual switch (isolated)"]
    SV["Lab server 192.168.56.30"] --> SW
    SW --> MON["Monitoring VM 192.168.56.10 ens160"]
    MON --> Z["Zeek event engine"]
    Z --> C["conn.log"]
    Z --> D["dns.log"]
    Z --> H["http.log"]
    C --> AN["Analyst: cat, zeek-cut, jq"]
    D --> AN
    H --> AN
```

Zeek creates one log per protocol analyser. The connection log is always produced; DNS and HTTP logs appear only when those protocols are recognised.

## IP Addressing Plan

| Device | Interface | IP address | Role |
|---|---|---|---|
| Host machine | `vboxnet0` | `192.168.56.1` | Virtual gateway, no guest DHCP |
| Monitoring VM | `ens160` | `192.168.56.10` | Runs Zeek, writes logs |
| Lab client | `ens160` | `192.168.56.20` | Generates DNS and HTTP |
| Lab server | `ens160` | `192.168.56.30` | DNS and HTTP service |
| Subnet | — | `192.168.56.0/24` | Isolated internal network only |

## Safety Requirements

- Use only `192.168.56.0/24` and only your own VMs.
- Never capture third-party traffic and never scan public IPs.
- Do not point a port scanner at anything except your lab server `192.168.56.30`.
- Bound live Zeek runs with `timeout` so no capture continues unattended.
- Store logs in a dedicated directory and delete them at the end of the lab.

## Initial Configuration

Install Zeek and prepare a log directory:

```bash
sudo apt install zeek -y
mkdir -p ~/zeek-lab
```

`apt install zeek` pulls the Zeek 6.x packages; `mkdir -p` creates a working directory. Privileges: `sudo` for installation only. Expected output: package installation lines ending cleanly. Verification: `zeek --version` should print a 6.x version string.

Zeek is often installed to `/opt/zeek/bin`, which may not be on your `PATH`. If `zeek --version` fails, use the full path or add it:

```bash
/opt/zeek/bin/zeek --version
export PATH="/opt/zeek/bin:$PATH"
```

`export PATH` adds the directory for the current shell only. Purpose: make `zeek` callable. Expected output: version line. If you open a new terminal, repeat the export or edit your shell profile.

## Step-by-Step Procedure

### Step 1: Run Zeek live on the lab interface

```bash
cd ~/zeek-lab
sudo timeout 90 zeek -i ens160 local
```

`-i ens160` selects the interface, and `local` loads Zeek's standard site policy scripts that produce the common logs. `timeout 90` bounds the run. Purpose: observe live lab traffic. Privileges: `sudo` for raw capture. Expected output: Zeek starts and prints status messages; after timeout, several `.log` files appear.

### Step 2: Generate controlled traffic from the client VM

While Zeek runs:

```bash
dig @192.168.56.30 www.lab.internal +short
curl -sS http://192.168.56.30/ -o /dev/null
python3 -c 'import socket; s=socket.socket(); s.settimeout(1); s.connect_ex(("192.168.56.30",9000)); s.close()'
```

The first command creates a DNS lookup, the second an HTTP GET, and the third a connection attempt to a closed lab port. `connect_ex` returns an error number instead of raising an exception, which is convenient for generating a failed-connection record. Expected output: DNS answer `192.168.56.30`, no curl error, and no visible output from Python.

### Step 3: Replay a saved pcap

If you created `lab.pcap` earlier, replay it without needing live privileges:

```bash
cd ~/zeek-lab
mkdir -p offline
cd offline
zeek -r ~/suricata-lab/lab.pcap local
ls -l
```

`-r` reads a pcap file instead of a live interface. Purpose: show that analysis is reproducible from stored evidence. Expected output: a set of `.log` files in `offline/`. No `sudo` is needed for replay because no capture socket is opened.

### Step 4: Read the connection log

```bash
cd ~/zeek-lab
cat conn.log
```

`cat` prints the tab-separated log. Purpose: see the structure. Zeek logs begin with `#` directive lines describing fields, then one line per connection. To show selected columns:

```bash
zeek-cut ts id.orig_h id.orig_p id.resp_h id.resp_p proto service conn_state duration orig_bytes resp_bytes < conn.log | head -10
```

`zeek-cut` extracts named columns; `< conn.log` feeds the file to standard input. Purpose: make the log readable. Expected output is a compact table of connections with lab addresses only.

### Step 5: Read DNS and HTTP logs

```bash
cat dns.log | zeek-cut ts id.orig_h query qtype_name rcode_name answers | head -10
cat http.log | zeek-cut ts id.orig_h id.resp_h method host uri status_code | head -10
```

These commands extract the most useful columns from each log. Purpose: correlate application-layer activity with connections. Expected output shows `www.lab.internal` in DNS and `GET /` in HTTP.

## Commands

The essential commands are `sudo timeout 90 zeek -i ens160 local` (live capture), `zeek -r lab.pcap local` (offline replay), `cat conn.log` (raw log), and `zeek-cut <fields> < conn.log` (column selection). Live capture requires `sudo`; offline replay does not. `local` is a script bundle that enables standard logs. `timeout` is the safety bound.

## Scripts

A small shell script replays a pcap and prints a concise summary of all three logs:

```bash
#!/usr/bin/env bash
# Purpose: replay a lab pcap with Zeek and summarise key log fields.
set -euo pipefail
PCAP=~/suricata-lab/lab.pcap
OUT=~/zeek-lab/offline
mkdir -p "$OUT"
cd "$OUT"
zeek -r "$PCAP" local
echo "--- connections ---"
zeek-cut id.orig_h id.orig_p id.resp_h id.resp_p proto conn_state < conn.log | head -10
echo "--- dns ---"
zeek-cut query qtype_name rcode_name < dns.log | head -10
echo "--- http ---"
zeek-cut method host uri status_code < http.log | head -10
```

`set -euo pipefail` stops on errors. `zeek -r` performs the replay. Each `zeek-cut` selects the most diagnostic fields. Run with `bash replay-summary.sh`. Expected output is three short tables. If `dns.log` does not exist, no DNS traffic was in the pcap; generate some and recapture.

## Expected Output

Illustrative `conn.log` row (Zeek 6.x, invented lab data):

```text
#fields ts uid id.orig_h id.orig_p id.resp_h id.resp_p proto service duration orig_bytes resp_bytes conn_state
1690000000.123456 CHhAvVGS1DHFjwGM9 192.168.56.20 52344 192.168.56.30 80 tcp http 0.045 312 128 SF
```

The connection ended in state `SF` (normal SYN/FIN exchange). A connection to the closed port would show `REJ` (rejected). All values are illustrative examples.

### Zeek Log Field Tables

 conn.log key fields:

| Field | Meaning | Example value |
|---|---|---|
| `ts` | Timestamp when the connection began | `1690000000.123456` |
| `uid` | Unique connection identifier used to link logs | `CHhAvVGS1DHFjwGM9` |
| `id.orig_h` | Source IP address | `192.168.56.20` |
| `id.orig_p` | Source port | `52344` |
| `id.resp_h` | Destination IP address | `192.168.56.30` |
| `id.resp_p` | Destination port | `80` |
| `proto` | Transport protocol | `tcp`, `udp`, `icmp` |
| `service` | Detected application protocol | `http`, `dns` |
| `duration` | Connection length in seconds | `0.045` |
| `orig_bytes` | Payload bytes sent by originator | `312` |
| `resp_bytes` | Payload bytes sent by responder | `128` |
| `conn_state` | Connection state summary | `SF`, `S0`, `REJ`, `RSTO` |

dns.log key fields:

| Field | Meaning | Example value |
|---|---|---|
| `ts` | Query timestamp | `1690000001.000000` |
| `uid` | Links the DNS record to its connection | `CHhAvVGS1DHFjwGM9` |
| `id.orig_h` | Client address | `192.168.56.20` |
| `query` | Queried name | `www.lab.internal` |
| `qtype_name` | Record type | `A`, `TXT`, `AAAA` |
| `rcode_name` | Response code | `NOERROR`, `NXDOMAIN` |
| `answers` | Returned answers | `192.168.56.30` |
| `TTLs` | Time-to-live values of answers | `60` |

http.log key fields:

| Field | Meaning | Example value |
|---|---|---|
| `ts` | Request timestamp | `1690000002.100000` |
| `uid` | Links HTTP to its connection | `CHhAvVGS1DHFjwGM9` |
| `id.orig_h` | Client address | `192.168.56.20` |
| `id.resp_h` | Server address | `192.168.56.30` |
| `method` | HTTP method | `GET`, `POST` |
| `host` | Host header value | `www.lab.internal` |
| `uri` | Requested path | `/` |
| `status_code` | Response status | `200`, `404` |
| `user_agent` | Client user-agent string | `curl/8.5.0` |

The shared `uid` field is what makes correlation possible: a `conn.log` entry, its `dns.log` entry, and its `http.log` entry can be joined on that identifier.

## Packet-Level Explanation

Zeek builds these logs from packet fields. For the HTTP connection, it sees the TCP three-way handshake: a SYN from `192.168.56.20:52344` to `192.168.56.30:80`, a SYN-ACK back, and an ACK, which yields `conn_state` `SF` when a clean FIN exchange follows. The TCP payload contains the HTTP request line `GET / HTTP/1.1` and a Host header, which become `method`, `uri`, and `host` in `http.log`. The DNS log entry comes from a separate UDP datagram whose DNS question section contains `www.lab.internal`; the response code field inside the DNS header becomes `rcode_name`. The failed connection to port 9000 produces a TCP reset from the server, giving `conn_state` `REJ`. No packet field is invented here; all derive from RFC 793 and RFC 1035 structures.

## Security Analysis

Connection logs are powerful because they summarise behaviour without storing full payloads. A host making hundreds of connections to distinct destination ports in a short time suggests scanning; a `conn_state` of `S0` (SYN sent, no reply) repeated many times suggests either a scan or a network problem. In this lab such patterns are produced deliberately and harmlessly, but the same fields support real detection. Zeek complements Suricata: Suricata answers "did a known pattern occur?", while Zeek answers "what happened?". Using both reduces blind spots. Because logs contain addresses and hostnames, store them only inside the lab and delete them when done.

## Verification

You have succeeded when:

- `zeek --version` reports 6.x.
- Live and offline runs produce `conn.log`, and the offline run produces `dns.log` and `http.log` if the pcap contained those protocols.
- All logged addresses are inside `192.168.56.0/24`.
- The `uid` of an HTTP record can be found in `conn.log`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `zeek: command not found` | Not on PATH | Use `/opt/zeek/bin/zeek` or export PATH |
| Permission denied on `-i` | Not root | Prefix with `sudo` |
| Empty `dns.log` | No DNS in pcap | Recapture with `dig` |
| `zeek-cut` field not found | Field name typo | Check `#fields` line in the log |
| Only `conn.log` produced | `local` scripts not loaded | Add `local` after the `-i` or `-r` option |

## Cleanup

Stop any running Zeek process and remove logs:

```bash
sudo pkill -f 'zeek -i' || true
rm -rf ~/zeek-lab
```

`pkill -f 'zeek -i'` targets live capture processes; `|| true` avoids failure when none run. `rm -rf` deletes only the directory you created. This is destructive, so confirm the path before running. Keep the pcap in `~/suricata-lab/` if another lab needs it.

## Questions

1. How does Zeek differ from Suricata in what it records?
2. What does `conn_state` `SF` tell you about a connection?
3. Why is the `uid` field important for analysis?
4. Which field in `dns.log` would reveal a non-existent domain response?
5. How could repeated `S0` states indicate a scan?

## References

- [Zeek Documentation](https://docs.zeek.org/) — Zeek Project, current (6.x). Accessed 2026-11-23.
- [Zeek Log Files: conn.log](https://docs.zeek.org/en/master/logs/conn.html) — Zeek Project, current. Accessed 2026-11-23.
- [Zeek Log Files: dns.log](https://docs.zeek.org/en/master/logs/dns.html) — Zeek Project, current. Accessed 2026-11-23.
- [Zeek Log Files: http.log](https://docs.zeek.org/en/master/logs/http.html) — Zeek Project, current. Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
