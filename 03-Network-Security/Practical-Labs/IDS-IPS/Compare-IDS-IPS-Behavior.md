---
title: Compare IDS and IPS Behavior
aliases:
  - IDS vs IPS Lab
  - Suricata IPS Inline Mode
tags:
  - network-security
  - ids
  - ips
  - suricata
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Compare IDS and IPS Behavior

> [!info]+ Key idea
>
> An IDS watches traffic and reports; an IPS sits in the traffic path and can also block it. In this lab you observe the same rule first in detection mode, then in inline mode on an isolated lab bridge, and compare what happens to packets and alerts.

> [!warning]+ Isolated lab only and change safety
>
> Work only on an isolated Ubuntu VM using the private range `192.168.56.0/24`. Never capture third-party traffic and never scan public IPs. Inline mode can drop packets: use only lab VMs, keep a rollback command ready, and never enable it on a bridged or production interface.

## Title

Comparing Detection-Only and Inline Prevention with Suricata

## Objective

Run Suricata first as a passive IDS and then as an inline IPS on a private lab link. Compare the effect of `alert` versus `drop` actions on traffic delivery and alert logs, and document the operational trade-offs of each mode.

## Difficulty

Advanced. Requires comfort with network namespaces or bridges and careful rollback discipline.

## Learning Outcomes

After this lab you can:

1. Explain the architectural difference between IDS and IPS placement.
2. Describe Suricata actions `alert`, `pass`, and `drop`.
3. Configure a simple inline bridge using `af-packet` on lab interfaces.
4. Demonstrate that a `drop` rule prevents a lab packet from reaching its destination.
5. List the risks of inline deployment and when detection-only is preferred.

## Prerequisites

- Completed [[Install-Suricata]] and [[Write-Basic-Detection-Rule]].
- Suricata 7.x compiled with AF_PACKET support; confirm with `suricata --build-info | grep AF_PACKET`.
- Two private lab interfaces or a virtual bridge you can dedicate to the exercise.
- Understanding of [[IDS-Fundamentals]] and [[IPS-Fundamentals]].

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Suricata | IDS and inline IPS engine | 7.x with AF_PACKET |
| `ip` | Create and manage the lab bridge | iproute2 |
| `ping`, `curl` | Test traffic delivery | bundled |
| `tail`, `jq` | Read alerts | coreutils / jq 1.6+ |
| `timeout` | Bound every run | coreutils |

## Lab Environment

The monitoring VM at `192.168.56.10` has two virtual adapters connected by an internal bridge: one toward the client side and one toward the server side. Both sides use only `192.168.56.0/24`. In passive mode, Suricata observes a mirror of the link and cannot drop packets. In inline mode, Suricata is attached to the bridge with `af-packet` so every frame passes through the engine before being forwarded. If your VM has only one adapter, use two host-only networks and place the monitoring VM between them; do not bridge to your physical network.

## Network Topology

```mermaid
flowchart LR
    CL["Lab client 192.168.56.20"] -->|"traffic"| B["Lab bridge on monitoring VM 192.168.56.10"]
    B -->|"forwarded"| SV["Lab server 192.168.56.30"]
    B --> IDS["Passive mode: copy of frames to Suricata"]
    IDS --> A1["alert only, traffic still delivered"]
    B --> IPS["Inline mode: frames pass through Suricata"]
    IPS --> A2["drop action, traffic blocked"]
```

The upper path shows IDS behaviour: a copy is inspected, delivery continues. The lower path shows IPS behaviour: the engine is in the path and can discard a frame before forwarding.

## IP Addressing Plan

| Device | Interface | IP address | Role |
|---|---|---|---|
| Host machine | `vboxnet0` | `192.168.56.1` | Virtual gateway, no guest DHCP |
| Monitoring VM | `ens160` (side A) | `192.168.56.10` | Client-facing bridge port |
| Monitoring VM | `ens161` (side B) | unbridged or `.11` | Server-facing bridge port |
| Lab client | `ens160` | `192.168.56.20` | Sends test traffic |
| Lab server | `ens160` | `192.168.56.30` | Receives test traffic |
| Subnet | — | `192.168.56.0/24` | Isolated internal network only |

## Safety Requirements

- Never enable inline mode on an interface that carries traffic you do not own.
- Keep both bridge ports inside `192.168.56.0/24`; never capture third-party traffic or scan public IPs.
- Take a VM snapshot before creating the bridge so a mistake can be reverted instantly.
- Always wrap inline Suricata in `timeout` so it cannot block the lab indefinitely.
- Keep the rollback commands (`ip link set ... up`, `suricata -T`) ready before starting.

## Initial Configuration

Create a Linux bridge on the monitoring VM and attach the two lab adapters:

```bash
sudo ip link add name labbr0 type bridge
sudo ip link set labbr0 up
sudo ip link set ens160 master labbr0
sudo ip link set ens161 master labbr0
sudo ip link set ens160 up
sudo ip link set ens161 up
```

`ip link add ... type bridge` creates `labbr0`; `master labbr0` slaves each adapter to it; the final `up` commands activate them. Purpose: forward frames between client and server through one Linux bridge. Privileges: `sudo`. Expected output: no errors. Verification: `bridge link show` lists both adapters as slaves. If an adapter disappears from `ip -br link`, the virtual NIC was detached; reattach it in the hypervisor.

Confirm AF_PACKET support:

```bash
suricata --build-info | grep -i af_packet
```

Expected output mentions `AF_PACKET` support. If absent, inline mode is unavailable; use passive mode only and note the limitation.

## Step-by-Step Procedure

### Step 1: Define a test rule with an alert action

Create `/etc/suricata/lab-inline.rules`:

```text
alert icmp any any -> 192.168.56.30 any (msg:"LAB ICMP to server observed"; sid:1000201; rev:1;)
```

Field by field: `alert` produces an alert but does not block; `icmp` matches ICMP packets; `any any -> 192.168.56.30 any` targets the lab server; `msg` labels it; `sid` is unique; `rev` is the revision. Purpose: establish a baseline where traffic is delivered.

Point your config at this file and validate:

```bash
suricata -T -c /etc/suricata/suricata.yaml -v
```

Expected: success. More than one `rule-files` entry is fine.

### Step 2: Run in passive IDS mode

```bash
sudo timeout 60 suricata -i ens160 -c /etc/suricata/suricata.yaml -v
```

From the client, send traffic through the bridge:

```bash
ping -c 3 192.168.56.30
```

Expected: three replies. Check alerts:

```bash
sudo tail -f /var/log/suricata/fast.log
```

The rule fires, but ping still succeeds. This is the defining IDS behaviour: detection without interference.

### Step 3: Change the action to drop

Edit the rule to:

```text
drop icmp any any -> 192.168.56.30 any (msg:"LAB ICMP to server blocked"; sid:1000201; rev:2;)
```

Increment `rev`. `drop` tells inline Suricata to discard the matching packet. Validate again with `suricata -T`.

### Step 4: Configure AF_PACKET inline mode

Add an AF_PACKET interface section to `/etc/suricata/suricata.yaml` (or use a dedicated inline config file). The essential part is:

```yaml
af-packet:
  - interface: ens160
    threads: 1
    defrag: yes
    cluster-type: cluster_flow
    copy-mode: ips
    copy-iface: ens161
  - interface: ens161
    threads: 1
    defrag: yes
    cluster-type: cluster_flow
    copy-mode: ips
    copy-iface: ens160
```

`copy-mode: ips` tells Suricata to forward packets between the paired interfaces after inspection; `copy-iface` names the peer; `cluster_flow` keeps a flow on one thread; `defrag: yes` reassembles fragments. Purpose: place the engine in the bridge path. Privileges: editing requires `sudo`, and running inline requires root.

Test the new config before running:

```bash
suricata -T -c /etc/suricata/suricata-inline.yaml -v
```

Expected: success. If the config parser rejects `copy-mode`, check your Suricata version's documentation.

### Step 5: Run inline and observe blocking

```bash
sudo timeout 45 suricata -c /etc/suricata/suricata-inline.yaml -v
```

Note that no `-i` is needed because the interfaces come from the YAML. While it runs, repeat from the client:

```bash
ping -c 3 192.168.56.30
```

Expected: zero replies, because ICMP echo requests are dropped. This is the defining IPS behaviour. Confirm the drop was logged:

```bash
sudo jq -r 'select(.event_type=="alert") | [.alert.action,.alert.signature,.src_ip,.dest_ip] | @tsv' /var/log/suricata/eve.json | tail -10
```

`alert.action` reports the action taken, for example `drop`. Expected output shows your signature with action `drop`.

### Step 6: Verify legitimate traffic is unaffected

```bash
curl -sS --max-time 5 http://192.168.56.30/ -o /dev/null && echo "HTTP delivered"
```

Expected: `HTTP delivered`, because the rule only matches ICMP. This demonstrates rule specificity: an IPS should block only what the rule describes.

## Commands

Key commands: `sudo ip link add name labbr0 type bridge` (create bridge), `sudo ip link set ens160 master labbr0` (attach adapter), `bridge link show` (verify), `suricata -T -c ...` (validate), `sudo timeout 60 suricata -i ens160 -c ...` (passive), `sudo timeout 45 suricata -c /etc/suricata/suricata-inline.yaml` (inline), and `ping -c 3 192.168.56.30` (test delivery). All bridge and capture commands need `sudo`.

## Scripts

A script that performs the comparison safely with bounded runs:

```bash
#!/usr/bin/env bash
# Purpose: compare passive delivery with inline blocking on a lab bridge.
set -euo pipefail
echo "--- passive mode, expect replies ---"
sudo timeout 20 suricata -i ens160 -c /etc/suricata/suricata.yaml -v >/tmp/suricata-passive.log 2>&1 &
PAS=$!
sleep 3
ping -c 2 192.168.56.30 || true
wait "$PAS" || true
echo "--- inline mode, expect blocking ---"
sudo timeout 20 suricata -c /etc/suricata/suricata-inline.yaml -v >/tmp/suricata-inline.log 2>&1 &
INL=$!
sleep 3
ping -c 2 192.168.56.30 || true
wait "$INL" || true
echo "--- drop actions logged ---"
sudo jq -r 'select(.event_type=="alert" and .alert.action=="drop") | .alert.signature' /var/log/suricata/eve.json | tail -5
```

`&` runs each engine in the background; `sleep 3` lets it start; `wait` reaps it; `|| true` keeps the script alive when `ping` fails or `timeout` returns non-zero. Purpose: run both modes without manual timing. Expected output shows replies in the passive section, no replies inline, and drop signatures at the end. If HTTP also fails inline, a rule or bridge configuration is too broad; stop and review.

## Expected Output

Illustrative passive ping result:

```text
2 packets transmitted, 2 received, 0% packet loss
```

Illustrative inline ping result:

```text
2 packets transmitted, 0 received, 100% packet loss
```

Illustrative `eve.json` action field: `"action": "drop"`. All values are invented examples for a lab with Suricata 7.x; real timing varies.

## Packet-Level Explanation

In passive mode, the engine receives a copy of the ICMP echo request: IPv4 header protocol number 1, source `192.168.56.20`, destination `192.168.56.30`, followed by an ICMP header of type 8. The rule matches those fields and writes an alert, while the original frame continues across the bridge, so an echo reply returns. In inline mode the AF_PACKET pair puts Suricata between `ens160` and `ens161`. When the same echo request arrives, the engine evaluates the `drop` rule before forwarding. Because the action is `drop`, the frame is discarded; no echo request reaches the server, no echo reply is generated, and the client sees 100% loss. The `alert.action` field in `eve.json` records which action was taken. TCP traffic is unaffected because the rule names only `icmp`, demonstrating that inline decisions are made per packet against decoded fields.

## Security Analysis

IDS placement is safer operationally: it cannot break traffic, but it can only report after the fact. IPS placement can stop an attack in real time, but a false positive becomes an outage. A single bad `drop` rule on a production link can block DNS, SSH, or routing updates. Inline mode also introduces a failure domain: if the engine crashes, traffic may stop unless a hardware or software bypass is configured. Latency and throughput matter because every frame is inspected. Common practice is to begin in detection-only mode, tune until false positives are negligible, then enable blocking for high-confidence rules and keep a documented rollback. See [[IDS-False-Positives]] and [[IDS-IPS-Deployment]] for deeper treatment.

## Verification

You have succeeded when:

- `bridge link show` lists both lab adapters under `labbr0`.
- Passive mode produces replies and an `alert` action.
- Inline mode produces no replies and a `drop` action in `eve.json`.
- HTTP to the lab server still succeeds inline.
- All traffic stayed within `192.168.56.0/24`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Bridge has no members | Wrong adapter names | Recheck `ip -br link` and re-add |
| No replies even in passive mode | Bridge forwarding disabled | Bring both slaves and bridge up |
| Inline drops all traffic | Rule too broad or copy-iface wrong | Stop engine, fix YAML, revalidate |
| `copy-mode` unknown | Unsupported version | Check `--build-info` and docs |
| SSH session lost during lab | Bridge touched the wrong adapter | Use hypervisor console and revert snapshot |

## Cleanup

Restore the VM to its original network state:

```bash
sudo pkill suricata || true
sudo ip link set ens160 nomaster
sudo ip link set ens161 nomaster
sudo ip link delete labbr0
```

`nomaster` detaches adapters from the bridge and `ip link delete` removes `labbr0`. Purpose: eliminate any chance of future traffic being forced through the engine. Verify with `bridge link show`, which should now be empty. If anything looks wrong, revert to the snapshot taken before the lab.

## Questions

1. Why can an IDS not stop a packet it has detected?
2. What does `copy-mode: ips` do in the AF_PACKET configuration?
3. Why is `rev` incremented when changing `alert` to `drop`?
4. Name one operational risk of inline mode and its mitigation.
5. Why should you start in detection-only mode before enabling blocking?

## References

- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [Suricata AF_PACKET IPS Mode Documentation](https://docs.suricata.io/en/latest/setting-up/ips/af-packet.html) — Open Information Security Foundation, current (7.x). Accessed 2026-11-23.
- [Suricata Rules: Drop Action](https://docs.suricata.io/en/latest/rules/actions.html) — Open Information Security Foundation, current. Accessed 2026-11-23.
- [Linux Bridge Command Documentation](https://www.kernel.org/doc/Documentation/networking/bridge.txt) — Linux Kernel Organization, current. Accessed 2026-11-23.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/) — Zeek Project, current (6.x). Accessed 2026-11-23.
