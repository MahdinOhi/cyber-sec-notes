---
title: Capture Traffic with Suricata
aliases:
  - Live Capture with Suricata
  - Suricata Packet Capture Lab
tags:
  - network-security
  - ids
  - suricata
  - packet-capture
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Capture Traffic with Suricata

> [!info]+ Key idea
>
> Suricata can watch a live interface or read a saved packet capture, and it turns raw frames into structured logs. This lab teaches you to capture only traffic you generate yourself on `192.168.56.0/24`, then read the resulting `fast.log` and `eve.json` files to understand what the engine recorded.

> [!warning]+ Isolated lab only
>
> Use an isolated Ubuntu VM on the private range `192.168.56.0/24`. Never capture third-party traffic and never scan public IPs. Only the three lab VMs you control may generate the packets you inspect.

## Title

Capturing and Reading Lab Traffic with Suricata

## Objective

Run Suricata in live capture mode and in offline pcap mode on traffic generated inside the isolated lab, then inspect the alerts and event logs it produces. You will learn how capture mode differs from read mode and how to confirm the engine actually saw your packets.

## Difficulty

Beginner. This lab assumes you completed [[Install-Suricata]] successfully.

## Learning Outcomes

After this lab you can:

1. Start Suricata on a private-range interface and stop it safely.
2. Generate controlled lab traffic with ordinary client commands.
3. Explain the roles of `fast.log`, `eve.json`, and `stats.log`.
4. Read alerts with `tail -f` and query structured events with `jq`.
5. Reproduce a capture from a saved pcap file with `suricata -r`.

## Prerequisites

- Completed [[Install-Suricata]] with a working Suricata 7.x install.
- The monitoring VM at `192.168.56.10`, a client at `192.168.56.20`, and a server at `192.168.56.30`.
- Basic shell skills and familiarity with [[TCP]] and [[DNS]].

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Suricata | Capture and log engine | 7.x |
| `ping` (iputils-ping) | Generate ICMP traffic | bundled |
| `curl` | Generate HTTP requests | bundled |
| `tcpdump` | Create a small pcap for offline replay | 4.99 |
| `jq` | Query JSON event records | 1.6+ |
| `timeout` | Bound every live capture | coreutils |

## Lab Environment

The monitoring VM runs Suricata on interface `ens160`, attached to an internal virtual switch shared only with the client and server VMs. No internet route is present during the exercise. The engine writes logs under `/var/log/suricata/`. Every packet observed is either a protocol handshake, a small HTTP request, or an ICMP echo from a VM you own.

## Network Topology

```mermaid
flowchart LR
    CL["Lab client 192.168.56.20"] -->|"ICMP, DNS, HTTP"| SW["Internal virtual switch (isolated)"]
    SV["Lab server 192.168.56.30"] --> SW
    SW -->|"shared segment"| MON["Monitoring VM 192.168.56.10 ens160"]
    MON --> CAP["Suricata capture engine"]
    CAP --> F["fast.log (text alerts)"]
    CAP --> J["eve.json (JSON events)"]
    CAP --> ST["stats.log (counters)"]
    F --> REV["Analyst: tail -f, jq"]
    J --> REV
```

The diagram shows the two paths out of the engine: human-readable alerts and machine-readable events. Both describe the same packets; only the format differs.

## IP Addressing Plan

| Device | Interface | IP address | Role |
|---|---|---|---|
| Host machine | `vboxnet0` | `192.168.56.1` | Virtual gateway, no guest DHCP |
| Monitoring VM | `ens160` | `192.168.56.10` | Runs Suricata capture |
| Lab client | `ens160` | `192.168.56.20` | Sends ICMP, DNS, HTTP |
| Lab server | `ens160` | `192.168.56.30` | Answers ICMP and serves HTTP |
| Capture subnet | — | `192.168.56.0/24` | Isolated only |

## Safety Requirements

- Capture exclusively on `192.168.56.0/24` and only from your own VMs.
- Never enable capture on a bridged adapter that can see third-party traffic.
- Never scan public IPs; all destinations in this lab are `192.168.56.20` or `.30`.
- Bound every live run with `timeout` so no background capture outlives the lab.
- Do not collect real credentials; use only the dummy `labuser` / `Lab-Only-Password-123` pair if a login is needed.

## Initial Configuration

Confirm the interface and prepare a working directory for the pcap:

```bash
ip -br addr show ens160
mkdir -p ~/suricata-lab
```

`ip -br addr show ens160` proves the monitoring address is present. `mkdir -p` creates the directory only if missing. Expected output: the address `192.168.56.10/24` and no errors. If your adapter has a different name, substitute it everywhere.

Verify the configuration parses before capturing:

```bash
suricata -T -c /etc/suricata/suricata.yaml
```

`-T` tests and exits; `-c` selects the config. No `sudo` is needed. A success message means the engine is ready.

## Step-by-Step Procedure

1. Start a short live capture in one terminal, writing alerts to the screen via a follow command in a second terminal later:

   ```bash
   sudo timeout 90 suricata -i ens160 -c /etc/suricata/suricata.yaml -v
   ```

   `-i ens160` selects the interface, `-c` selects the config, `-v` prints verbose startup details, and `timeout 90` limits the run. Purpose: open the capture socket for ninety seconds. Expected output includes `Using interface ens160` and a running packet counter. Privileges: `sudo` for raw capture.

2. From the client VM, generate controlled traffic during that window:

   ```bash
   ping -c 4 192.168.56.30
   curl -sS http://192.168.56.30/ -o /dev/null
   ```

   `ping -c 4` sends four ICMP echo requests. `curl -sS` fetches a page silently but shows errors; `-o /dev/null` discards the body. Purpose: create deterministic packets for the engine to see. Expected output is four echo replies and no curl error. A common error is `Destination host unreachable`, meaning the server VM is not on the internal network.

3. While the capture runs, follow the alert log in a second terminal:

   ```bash
   sudo tail -f /var/log/suricata/fast.log
   ```

   `tail -f` prints new lines as they appear. Purpose: observe alerts in near real time. With no rules enabled, no lines appear, which is expected; the file still records engine status in `suricata.log`. Press `Ctrl+C` to stop following.

4. After the capture ends, query structured events with `jq`:

   ```bash
   sudo jq -r 'select(.event_type=="flow") | [.src_ip, .dest_ip, .proto, .app_proto] | @tsv' /var/log/suricata/eve.json | head -20
   ```

   `jq -r` outputs raw strings. The filter selects records where `event_type` is `flow`, then prints source IP, destination IP, protocol number, and application protocol as tab-separated columns. Purpose: confirm the engine saw your flows. Expected output is lines such as `192.168.56.20  192.168.56.30  6  http`. Protocol number 6 means TCP, 1 means ICMP, 17 means UDP.

5. Create a pcap with `tcpdump` and replay it offline:

   ```bash
   sudo timeout 15 tcpdump -i ens160 -w ~/suricata-lab/lab.pcap host 192.168.56.20 or host 192.168.56.30
   sudo suricata -r ~/suricata-lab/lab.pcap -c /etc/suricata/suricata.yaml -v
   ```

   `-i ens160` chooses the interface and `-w` writes the capture file. The `host ... or host ...` filter keeps only your two lab VMs. `suricata -r` reads a pcap instead of a live interface. Purpose: show that detection logic is identical for live and stored traffic. Expected output from `-r` includes `Reading pcap file` and packet counts. Privileges: `sudo` is needed for `tcpdump` capture, not for replay.

6. Count records to verify volume:

   ```bash
   sudo wc -l /var/log/suricata/fast.log /var/log/suricata/eve.json
   ```

   `wc -l` counts lines. Expected result: `eve.json` has many lines (one JSON object per event) while `fast.log` may be empty without rules.

## Commands

The central commands are `sudo suricata -i ens160 -c /etc/suricata/suricata.yaml -v` (live capture), `sudo tail -f /var/log/suricata/fast.log` (watch alerts), `sudo jq -r '...' /var/log/suricata/eve.json` (query events), `sudo tcpdump -i ens160 -w lab.pcap host ...` (save a pcap), and `sudo suricata -r lab.pcap -c ...` (offline replay). All live capture requires `sudo`; replay does not. `timeout` is a safety wrapper, not a Suricata flag.

## Scripts

A script that runs a bounded capture and then summarises flows saves repeated typing. Save as `capture-and-summarize.sh`:

```bash
#!/usr/bin/env bash
# Purpose: run a 60-second lab capture, then print observed flows.
set -euo pipefail
IFACE=ens160
CONF=/etc/suricata/suricata.yaml
EVE=/var/log/suricata/eve.json
sudo timeout 60 suricata -i "$IFACE" -c "$CONF" -v
echo "--- flows seen ---"
sudo jq -r 'select(.event_type=="flow") | [.src_ip,.dest_ip,.proto,.app_proto] | @tsv' "$EVE" | head -20
```

`set -euo pipefail` stops on errors. Variables keep the interface and paths in one place. The `jq` filter prints a compact flow table. Run with `bash capture-and-summarize.sh`. Expected output is the verbose engine startup, then a list of lab-internal flows. If no flows appear, confirm you generated traffic during the sixty-second window.

## Expected Output

Illustrative `jq` output (Suricata 7.x, lab traffic only):

```text
192.168.56.20   192.168.56.30   1   icmp
192.168.56.20   192.168.56.30   6   http
192.168.56.30   192.168.56.20   6   http
```

These lines are invented examples, not a real capture. They show that source and destination stay inside the lab range. An empty `fast.log` on a fresh install is normal because no detection rules have been added yet; [[Write-Basic-Detection-Rule]] fixes that.

## Packet-Level Explanation

Every line in `eve.json` comes from decoded packet fields. For the ICMP example, the engine reads the IPv4 header source `192.168.56.20`, destination `192.168.56.30`, and IP protocol number 1, then the ICMP header type 8 (echo request) or 0 (echo reply). For the HTTP example, it reads IP protocol 6, the TCP source and destination ports, and then the HTTP request line inside the TCP payload. A rule such as:

```text
alert tcp any any -> any any (msg:"LAB HTTP GET observed"; http.method; content:"GET"; sid:1000010; rev:1;)
```

would match because `http.method` is populated from the decoded request and contains the bytes `GET`. Field by field: `alert` means produce an alert; `tcp` limits the protocol; `any any` is source address and port; `->` gives direction; `any any` is destination; `msg` is the human label; `http.method` is the sticky buffer holding the request verb; `content:"GET"` is the byte pattern; `sid:1000010` is the unique rule ID; `rev:1` is the revision. Without a decoded HTTP method, the content match cannot occur, which is why packet-level understanding matters.

## Security Analysis

Capturing on a shared virtual segment means the monitoring VM can see traffic intended for other VMs. That is useful for detection but sensitive: any clear-text protocol would expose its payload. Restrict observation to lab addresses with a capture filter, keep the virtual switch internal, and delete pcaps when finished. Suricata itself does not block traffic in this configuration; it only records it. If you later enable inline mode (IPS), a bad rule could drop legitimate lab traffic, so always test rules in detection mode first, as covered in [[Compare-IDS-IPS-Behavior]].

## Verification

You have succeeded when:

- The live run reports the correct interface and no permission errors.
- `eve.json` contains `flow` events whose addresses are only `192.168.56.20` and `.30`.
- The pcap replay completes and produces the same kinds of events.
- All capture processes have exited because `timeout` ended them.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Permission denied` opening interface | Not root | Prefix with `sudo` |
| `eve.json` has no `flow` events | No traffic during window | Re-run and generate traffic simultaneously |
| `curl` fails with connection refused | No web service on server | Start the lab HTTP service first |
| `jq: command not found` | jq not installed | `sudo apt install jq -y` |
| Suricata still running after lab | `timeout` omitted | `sudo pkill suricata` and review commands |

## Cleanup

Remove only the files you created for this exercise:

```bash
sudo pkill suricata || true
rm -f ~/suricata-lab/lab.pcap
sudo truncate -s 0 /var/log/suricata/fast.log
```

`pkill suricata` stops any leftover engine; `|| true` keeps the script from failing if none exists. `rm` deletes the pcap because it contains lab traffic. `truncate -s 0` empties the alert log without changing its permissions. Do not delete `eve.json` if later labs will read it; otherwise archive it to `~/suricata-lab/`.

## Questions

1. What is the difference between `suricata -i` and `suricata -r`?
2. Why is `sudo` needed for live capture but not for pcap replay?
3. What does IP protocol number 6 tell you about a flow in `eve.json`?
4. Why would `fast.log` be empty on a fresh installation even though `eve.json` has flows?
5. How does a capture filter such as `host 192.168.56.20` improve safety?

## References

- [Suricata User Guide — Command Line Options](https://docs.suricata.io/en/latest/command-line-options.html) — Open Information Security Foundation, current (7.x). Accessed 2026-11-23.
- [Suricata Eve JSON Output](https://docs.suricata.io/en/latest/output/eve/eve-json-output.html) — Open Information Security Foundation, current. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [tcpdump Man Page](https://www.tcpdump.org/manpages/tcpdump.1.html) — Tcpdump Group, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, current. Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, 1981. Accessed 2026-11-23.
