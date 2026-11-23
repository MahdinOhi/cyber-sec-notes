---
title: Install and Verify Suricata
aliases:
  - Suricata Installation Lab
  - Install Suricata on Ubuntu
tags:
  - network-security
  - ids
  - suricata
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Install and Verify Suricata

> [!info]+ Key idea
>
> Suricata is a network security monitoring engine that inspects live traffic or saved packet captures and produces structured alerts. In this lab you install it on an isolated Ubuntu VM, confirm its configuration parses cleanly, and prove it can read a private-range interface without touching any real network.

> [!warning]+ Isolated lab only
>
> Work only inside an isolated Ubuntu 24.04 virtual machine on the private range `192.168.56.0/24`. Never capture third-party traffic and never scan public IPs. The interface names and addresses below are lab-only examples.

## Title

Install and Verify Suricata on an Isolated Ubuntu VM

## Objective

Install Suricata 7.x from the Ubuntu package repository, inspect its default configuration, validate that configuration with the built-in test mode, and run the engine once against a private lab interface. By the end you will have a working detection platform and will understand what the installer changes on the system.

## Difficulty

Beginner to intermediate. You need comfort with the Linux shell, `sudo`, and editing text files.

## Learning Outcomes

After this lab you can:

1. Explain what Suricata does and where it sits in a monitoring pipeline.
2. Install Suricata and identify the files and directories it creates.
3. Validate a configuration with `suricata -T` and interpret the result.
4. Start Suricata on a specific private-range interface and confirm it is reading packets.
5. Recognise common installation and startup errors before they waste lab time.

## Prerequisites

- Ubuntu 24.04 LTS VM with internet access **only during package installation**, then moved to an internal-only network.
- A user with `sudo` rights (`labuser` / `Lab-Only-Password-123` is the lab dummy credential).
- Basic knowledge of [[TCP]], [[IP]], and [[DNS]] from `01-Networking-Fundamentals/`.
- Familiarity with the concept of an intrusion detection system from [[IDS-Fundamentals]].

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Ubuntu 24.04 LTS | Host operating system for the engine | 24.04 |
| Suricata | Network IDS engine | 7.x |
| `ip` (iproute2) | Confirm the live interface name | bundled |
| `systemctl` | Inspect the service unit | systemd 255 |
| `nano` or `vim` | Edit configuration files | bundled |
| `curl` | Fetch a local test page later | bundled |

## Lab Environment

A single Ubuntu VM acts as the monitoring host. Its primary network adapter is attached to an internal (host-only) virtual switch with no route to the internet. The adapter is expected to be named `ens160`, but real names vary, so you will confirm it before starting the engine. Two other lab VMs (a client and a server) share the same switch and generate the traffic you will inspect in later labs.

No production traffic is present. All addresses are from RFC 5737 / RFC 1918 style private space, specifically `192.168.56.0/24`.

## Network Topology

```mermaid
flowchart LR
    C["Lab client 192.168.56.20"] -->|"generated traffic"| SW["Internal virtual switch (isolated)"]
    S["Lab server 192.168.56.30"] --> SW
    SW -->|"mirror / shared segment"| M["Monitoring VM 192.168.56.10, interface ens160"]
    M --> E["Suricata engine"]
    E --> A["Alerts: fast.log and eve.json"]
    A --> R["Analyst review with tail and jq"]
```

The monitoring VM sees traffic because the virtual switch delivers all frames on the shared internal network to every port, similar to a hub. In a physical network you would use a SPAN port or a network TAP instead; that is described in [[IDS-IPS-Deployment]].

## IP Addressing Plan

| Device | Interface | IP address | Role |
|---|---|---|---|
| Host machine | `vboxnet0` | `192.168.56.1` | Virtual gateway, no DHCP to guests |
| Monitoring VM | `ens160` | `192.168.56.10` | Runs Suricata |
| Lab client | `ens160` | `192.168.56.20` | Generates test traffic |
| Lab server | `ens160` | `192.168.56.30` | DNS and HTTP test services |
| Subnet | — | `192.168.56.0/24` | Isolated internal network only |

## Safety Requirements

- Use only the private range `192.168.56.0/24`.
- Keep the VM network set to internal or host-only; never bridged to a production network.
- Never capture third-party traffic. If you see an address outside the plan, stop and investigate the VM network setting.
- Never scan public IPs. All traffic you generate stays between the three lab VMs.
- Take a VM snapshot before installing packages so you can revert cleanly.
- Installing packages requires internet temporarily; disconnect that adapter before generating or capturing lab traffic.

## Initial Configuration

Confirm the interface name and address before configuring the engine:

```bash
ip -br link
ip -br addr
```

`ip -br link` lists interfaces in a compact form; `-br` means brief. `ip -br addr` shows assigned addresses. Purpose: identify the adapter that holds `192.168.56.10`. Expected output is a line such as `ens160 UP 00:0c:29:aa:bb:cc`. A common error is assuming the name is `eth0`; if your output says `enp0s3`, use that name everywhere this lab says `ens160`.

Set a static address if one is not already present (adjust the interface name to match):

```bash
sudo ip addr add 192.168.56.10/24 dev ens160
sudo ip link set ens160 up
```

`sudo ip addr add` assigns the address; `/24` is the prefix length. `ip link set ... up` brings the interface online. Privileges: `sudo` is required because this changes network configuration. Verification: `ip -br addr show ens160` must list `192.168.56.10/24`.

## Step-by-Step Procedure

1. Update the package index so the installer sees current metadata:

   ```bash
   sudo apt update
   ```

   Purpose: refresh the list of available packages. No flags beyond `update`. Expected output ends with a line like `Reading package lists... Done`. An error such as `Temporary failure resolving` means the VM has no temporary internet route; fix that before continuing.

2. Install Suricata:

   ```bash
   sudo apt install suricata -y
   ```

   `-y` auto-answers yes. Expected output shows packages such as `suricata`, `libhtp2`, and `libmaxminddb0` being installed. Privileges: `sudo`. This step may start the service automatically; that is fine because no traffic exists yet.

3. Inspect what was installed:

   ```bash
   suricata --build-info
   dpkg -L suricata | head -40
   ```

   `--build-info` prints compile features and version. `dpkg -L` lists installed files; `head -40` shows the first forty. Purpose: confirm version 7.x and locate the configuration. Expected output includes `Suricata 7.x` and paths such as `/etc/suricata/suricata.yaml`.

4. Back up the configuration before editing:

   ```bash
   sudo cp /etc/suricata/suricata.yaml /etc/suricata/suricata.yaml.orig
   ```

   `cp` copies the file; the `.orig` suffix preserves a fallback. Verification: `ls -l /etc/suricata/suricata.yaml*` shows both files.

5. Validate the default configuration with test mode:

   ```bash
   suricata -T -c /etc/suricata/suricata.yaml -v
   ```

   `-T` means test configuration and exit without capturing, `-c` selects the config file, and `-v` increases verbosity. Purpose: catch syntax errors before running live. Expected output ends with `Configuration provided was successfully loaded. Exiting.` An error such as `Unknown key` means the file was edited incorrectly; restore from `.orig`.

6. Confirm the rule and log paths in the configuration:

   ```bash
   grep -E 'rule-files|default-rule-path|log-dir|interface' /etc/suricata/suricata.yaml | head -20
   ```

   `grep -E` matches any of the patterns. Purpose: locate where rules and logs live. Expected output includes `/var/lib/suricata/rules` and `/var/log/suricata`.

7. Run Suricata once against the lab interface for a short, bounded period:

   ```bash
   sudo timeout 20 suricata -i ens160 -c /etc/suricata/suricata.yaml -v
   ```

   `-i ens160` selects the monitoring interface, `-c` selects the config, `-v` is verbose, and `timeout 20` stops it after twenty seconds so it cannot run unattended. Purpose: prove the engine can open the interface. Expected output includes `Using interface ens160` and counters for received packets. Privileges: `sudo` is required for raw socket capture.

8. Confirm log files were created:

   ```bash
   sudo ls -l /var/log/suricata/
   ```

   Expected output lists `fast.log`, `eve.json`, `stats.log`, and `suricata.log`.

## Commands

Each command above is explained in the procedure. The essential set is: `ip -br link` (find interface), `sudo apt install suricata -y` (install), `suricata --build-info` (version check), `suricata -T -c /etc/suricata/suricata.yaml -v` (validate config), `sudo timeout 20 suricata -i ens160 -c /etc/suricata/suricata.yaml -v` (bounded live run), and `sudo ls -l /var/log/suricata/` (verify output). All capture commands need `sudo`; the `-T` test does not.

## Scripts

A small shell script makes the post-install check repeatable. Save it as `check-suricata.sh` in your home directory:

```bash
#!/usr/bin/env bash
# Purpose: confirm Suricata is installed, config is valid, and logs exist.
set -euo pipefail
CONF=/etc/suricata/suricata.yaml
suricata --build-info | grep -i 'Suricata'
suricata -T -c "$CONF" -v | tail -3
sudo test -f /var/log/suricata/eve.json && echo "eve.json present"
echo "Lab check complete"
```

`set -euo pipefail` makes the script stop on errors and undefined variables. `suricata --build-info | grep -i 'Suricata'` prints the version line. `tail -3` shows the last three lines of the test output. The test for `eve.json` confirms logging works. Run it with `bash check-suricata.sh`. Expected output is a version line, a success line, `eve.json present`, and `Lab check complete`. If the config test fails, the script stops immediately because of `set -e`.

## Expected Output

Illustrative output from `suricata -T` (Suricata 7.x):

```text
Notice: suricata: This is Suricata version 7.0.x running in SYSTEM mode
Info: suricata: [ERRCODE: SC_ERR_NO_RULES(42)] - No rules loaded from ...
Notice: suricata: Configuration provided was successfully loaded. Exiting.
```

The "no rules loaded" notice is normal on a fresh install before rule files are added; it is not a failure. Illustrative output from the bounded live run:

```text
Notice: suricata: Using interface ens160
Info: suricata: Running in live mode
^C
```

`^C` or the timeout ending the process is expected. All of this is illustrative, not copied from a real capture.

## Packet-Level Explanation

Suricata does not create packets; it reads copies of them. When the engine opens `ens160`, the kernel hands it a stream of Ethernet frames from the internal virtual switch. Each frame carries an IPv4 header with source and destination addresses inside `192.168.56.0/24`, then a TCP, UDP, or ICMP header. Suricata decodes these layers in order and compares them against its rule set. For example, a UDP packet destined to port 53 with a DNS query name will be parsed by the DNS application-layer parser, which extracts the `dns.query` buffer described in [[Write-Basic-Detection-Rule]]. Understanding this layering matters because a rule that names a field the decoder never produced can never match. Later labs show exactly which packet fields cause alerts.

## Security Analysis

Installing an IDS changes the host's attack surface. Suricata opens a raw capture socket, which requires elevated privileges, so run it as `sudo` only for the capture process and avoid running other tools as root. Because the engine inspects every frame on the segment, it can see passwords sent in clear text; in this lab the only credentials are the dummy `labuser` values, and you should never enable capture on a network where real credentials traverse. Keep rule updates from trusted official sources only, because a malicious rule could generate false alerts or leak data. The IDS is a detection control, not a prevention control; see [[Compare-IDS-IPS-Behavior]] for the difference.

## Verification

You have succeeded when all of the following hold:

- `suricata --build-info` reports version 7.x.
- `suricata -T -c /etc/suricata/suricata.yaml` exits with a success message.
- `sudo timeout 20 suricata -i ens160 -c /etc/suricata/suricata.yaml -v` runs without an interface error.
- `/var/log/suricata/fast.log`, `eve.json`, and `stats.log` exist and are writable.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Temporary failure resolving` during `apt` | No temporary internet route | Reconnect the NAT adapter for installation only |
| `No such interface ens160` | Different adapter name | Use the name from `ip -br link` |
| `Permission denied` on capture | Missing privileges | Prefix the command with `sudo` |
| `Could not open rule file` | Missing or wrong path | Restore config from `.orig` and recheck `rule-files` |
| Empty log directory | Engine never ran live | Repeat the bounded run with `-v` and read errors |

## Cleanup

Stop any running engine before moving on:

```bash
sudo systemctl stop suricata
sudo systemctl disable suricata
```

`stop` ends the service and `disable` prevents it starting at boot. This prevents a background capture from filling the log directory. Do not delete `/var/log/suricata/` yet; later labs use those files. Keep the snapshot you took before installation so you can revert if needed.

## Questions

1. Why does Suricata need `sudo` for live capture but not for `suricata -T`?
2. What is the difference between `fast.log` and `eve.json` in terms of structure?
3. Why is it important to confirm the interface name instead of assuming `eth0`?
4. What does the "no rules loaded" notice tell you about a fresh installation?
5. How would you verify the engine is still reading packets after an hour?

## References

- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/) — Open Information Security Foundation, current (7.x). Accessed 2026-11-23.
- [Suricata Installation Documentation](https://docs.suricata.io/en/latest/install.html) — Open Information Security Foundation, current. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/) — Zeek Project, current (6.x). Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, current. Accessed 2026-11-23.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF, 2010. Accessed 2026-11-23.
