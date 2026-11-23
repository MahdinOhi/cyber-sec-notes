---
title: Configure Host Firewall
aliases:
  - Linux Firewall Lab
  - UFW Host Firewall
  - nftables Host Hardening
tags:
  - system-security
  - linux-hardening
  - firewall
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Configure Host Firewall

> [!info]+ Key idea
>
> A host firewall controls which network connections can reach or leave a single machine, adding a layer of defence even when network firewalls exist. This lab builds a default-deny inbound policy with UFW, verifies it from another host, and explains how to recover if a rule cuts off your access.

## Lab Title

Configure a Default-Deny Host Firewall with UFW on an Isolated Ubuntu Virtual Machine.

## Objective

By the end of this lab you will be able to describe the role of a host firewall, back up the current firewall state, set a default policy of denying incoming traffic and allowing outgoing traffic, allow only the SSH management connection from a specific lab address, enable the firewall, verify the rules from a second machine, and remove or roll back the rules safely.

## Difficulty Level

Intermediate. You will change packet-filtering rules that affect live network access, so you must follow the safety order exactly.

## Required Knowledge

A firewall is a mechanism that permits or blocks network traffic according to a set of rules. A host firewall runs on the machine itself, unlike a network firewall that protects many machines. UFW (Uncomplicated Firewall) is Ubuntu's user-friendly front end for iptables/nftables, the kernel packet-filtering framework. A default policy defines what happens to traffic that matches no rule; a default-deny inbound policy blocks everything unless explicitly allowed. A stateful firewall automatically permits reply traffic for connections that were allowed outbound. Read [[Firewall-Configuration]] and [[Firewall-Rules]] for the design theory, and [[Host-Based-Intrusion-Detection]] for how host controls fit into endpoint defence.

## Required Tools

- VirtualBox or VMware Workstation Player.
- An Ubuntu 24.04 LTS server VM on a host-only network (`192.168.56.10`) with a snapshot named `pre-firewall`.
- A second machine on the same network (the host at `192.168.56.1`, or a client VM) with an SSH client.
- `ufw` on the server (install with `sudo apt install ufw` if missing) and `ssh`.
- Dummy account `labuser` with password `Lab-Only-Password-123`.

## Lab Environment

Use two machines on the isolated `192.168.56.0/24` host-only network: the server VM you are hardening and a client used to test connectivity. The network has no internet route and contains no real systems. Take the server snapshot before enabling the firewall. All addresses and credentials are dummy values.

## Network and System Architecture

The client is the only machine allowed to open SSH to the server. All other inbound connections are denied by default, while the server may still initiate outbound connections and receive their replies.

```mermaid
flowchart TD
    CLIENT["Client (192.168.56.1)"]
    SWITCH["Host-only switch (192.168.56.0/24)"]
    FW["UFW on server VM (default deny inbound)"]
    SSH["SSH :22 allowed from 192.168.56.1"]
    OTHER["Other inbound ports blocked"]
    CONSOLE["Hypervisor console (recovery path)"]
    SNAP["Snapshot: pre-firewall"]
    CLIENT -- "SSH :22 allowed" --> SWITCH
    SWITCH --- FW
    FW --- SSH
    FW --- OTHER
    CONSOLE --- FW
    FW --- SNAP
```

The console link in the diagram matters: if the firewall rule is wrong, SSH through the switch may stop working, but the console still gives you local access to fix it or restore the snapshot.

## Safety Requirements

> [!warning]+ Lockout warning
>
> Enabling a firewall with the wrong rules can block your own SSH session instantly. Add a rule that allows your management address before you enable UFW, keep an existing SSH session open, and keep the hypervisor console available. If you lose access, sign in through the console and either run `sudo ufw disable` or restore the `pre-firewall` snapshot. Never configure a firewall on a remote production host without out-of-band access and a tested rollback.

Work only on the isolated lab network. Confirm each rule with `ufw status` before enabling. Do not add broad allow rules such as `allow all`; the point of the lab is least privilege.

## Initial System State

Confirm UFW is installed and inactive, and save the starting state:

```bash
sudo ufw status verbose
ufw status > ~/ufw-before.txt 2>/dev/null || true
```

`ufw status verbose` prints the current policy and rules; an inactive firewall reports `Status: inactive`. `sudo` is required because firewall changes touch kernel packet-filtering state. The second line records the starting state for later comparison, suppressing errors with `2>/dev/null || true` so the command is harmless. Verification: note whether UFW is active before you begin.

## Step-by-Step Procedure

1. From the client, confirm SSH to the server works before any change.
2. On the server, set the default policies: deny incoming, allow outgoing.
3. Add a specific rule allowing TCP port 22 from the client's lab address only.
4. Optionally allow loopback traffic so local services keep working.
5. Review the pending rules with `ufw status` while the firewall is still inactive.
6. Enable UFW and confirm it starts automatically at boot.
7. From the client, verify SSH still works and that an unrelated port is refused.
8. Inspect numbered rules so you know which to delete during cleanup.
9. Save the resulting state to a file for your notes.

## Commands and Scripts

```bash
# On the CLIENT: confirm access before any change.
ssh labuser@192.168.56.10 'echo pre-firewall-ok'
```

This establishes the baseline that SSH works. If it fails now, fix connectivity before hardening; a firewall cannot repair an existing problem.

```bash
# On the SERVER: set safe defaults and allow SSH from the management host.
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.1 to any port 22 proto tcp
sudo ufw allow in on lo
```

`default deny incoming` blocks all unsolicited inbound connections. `default allow outgoing` lets the server reach other hosts and, because the firewall is stateful, receive the replies. The `allow from ... to any port 22 proto tcp` rule is the precise exception that permits only the client address to reach SSH over TCP. `allow in on lo` permits loopback traffic so local processes can talk to each other. Each command requires `sudo`.

```bash
# On the SERVER: review rules BEFORE enabling (critical safety check).
sudo ufw status verbose
```

The output should show `Default: deny (incoming), allow (outgoing)` and the SSH rule limited to `192.168.56.1`. Check this carefully; if the SSH rule is missing or has the wrong address, do not enable UFW yet. This is the last safe point before rules take effect.

```bash
# On the SERVER: enable the firewall and confirm boot persistence.
sudo ufw enable
sudo ufw status verbose
```

`enable` activates UFW and configures it to start at boot. The command may warn that existing SSH connections could be disturbed; that is expected, and you added the allow rule first. The second command confirms `Status: active` and lists the rules.

```bash
# On the CLIENT and SERVER: verify allowed and denied traffic.
ssh labuser@192.168.56.10 'echo firewall-ssh-ok'
sudo ufw status numbered
# Example output on Ubuntu 24.04 (illustrative):
# [ 1] 22/tcp   ALLOW IN  192.168.56.1
# [ 2] Anywhere ALLOW IN  on lo
```

The SSH command should succeed, proving the allow rule works. `status numbered` assigns an index to each rule so a specific one can be deleted later. The example is illustrative; use your own rule numbers.

```bash
# On the CLIENT: confirm an unallowed port is blocked.
nc -vz -w 3 192.168.56.10 12345
```

`nc` (netcat) attempts a TCP connection to port 12345 with a 3-second timeout. With no rule allowing that port, the connection should fail or time out. Install netcat with `sudo apt install netcat-openbsd` on the client if needed. This verifies the default-deny policy rather than just the allow rule.

## Expected Output

After enabling, `ufw status verbose` reports `Status: active`, a default of deny incoming and allow outgoing, and only the two allow rules you created (SSH from `192.168.56.1` and loopback). From the client, SSH succeeds and prints `firewall-ssh-ok`, while the connection to port 12345 is refused or times out. If SSH fails after enabling, the allow rule is wrong; use the console recovery path immediately. The sample status lines are illustrative and your rule numbering may differ.

## Technical Explanation

A host firewall filters packets in the kernel before they reach a listening application, so even a vulnerable service cannot be reached if no rule admits traffic to it. UFW simplifies rule writing but still programs the kernel's netfilter framework underneath, so the same principles apply. The default policy is the most important decision: default-allow means you must remember to block every bad thing, while default-deny means you explicitly permit only what is needed. Default-deny is safer because it fails closed, an application of [[Fail-Safe-Defaults]].

The firewall is stateful, meaning it tracks connections. When the server initiates an outbound connection, reply packets are recognised as part of that connection and allowed back in without a separate rule. This is why `default allow outgoing` does not require you to open a huge range of inbound ports for replies. Restricting the SSH rule to a single source address is stronger than allowing port 22 from anywhere, because an attacker on a different machine cannot even attempt to connect. On a real network you would combine this with key-only SSH authentication, as practised in [[Configure-SSH-Securely]], so two independent controls protect the same channel.

Rule order matters in packet filtering: rules are evaluated from top to bottom and the first match decides the outcome. UFW abstracts this with `status numbered`, which lets you delete a specific rule with `sudo ufw delete <number>`. Before deleting a rule that permits your own access, make sure you can still reach the machine through the console, or you risk repeating the lockout scenario. For environments needing more complex policy, UFW is a wrapper and nftables can express richer rulesets directly; that comparison is discussed in [[Firewall-Configuration]].

## Verification Procedure

Verify both the rule set and its real network effect:

```bash
sudo ufw status verbose
sudo ufw show added
ssh labuser@192.168.56.10 'echo final-verify-ok'
```

`status verbose` confirms the active policy, and `show added` lists the exact commands UFW applied, which is useful evidence for a baseline record. The SSH test from the client must still succeed. Additionally, from a second machine whose address is not `192.168.56.1`, attempt SSH and confirm it is refused; this proves the source restriction works. Record all outputs in your lab notes.

## Common Errors

- Enabling UFW before adding the SSH allow rule, which causes immediate lockout.
- Allowing port 22 from anywhere instead of from the specific management address.
- Forgetting loopback, which can break local services that use `127.0.0.1`.
- Assuming a default-deny policy blocks outbound replies; stateful tracking permits them automatically.
- Deleting the SSH rule during cleanup while still connected remotely.

## Troubleshooting

If SSH stops working after `ufw enable`, use the hypervisor console to sign in locally, then run `sudo ufw disable` to restore access immediately. Once you are back in, correct the rule and re-enable. If the console is not available, restore the `pre-firewall` snapshot from the hypervisor menu. If a service on the server cannot reach the internet, check `default allow outgoing` and any application-specific rules. If a rule does not behave as expected, inspect `sudo ufw show added` to see what was really applied.

## Security Observations

A host firewall is a strong example of defence in depth: even if a service is accidentally left running or has a vulnerability, traffic may never reach it. Default-deny also makes the allowed set explicit and reviewable, which helps audits and reduces surprises. The main limitation is that a firewall cannot protect against abuse of a connection that is legitimately allowed, so it does not replace patching, strong authentication, or application security. Firewall state is also a configuration that can drift, so it belongs under [[Configuration-Drift]] monitoring and [[Security-Baseline-Validation]]. This lab complements [[Unnecessary-Services]]: remove what you do not need, then block what remains.

## Cleanup Procedure

Return the firewall to its original state and restore the snapshot:

```bash
sudo ufw disable
sudo ufw reset
rm -f ~/ufw-before.txt
```

`disable` stops the firewall immediately, and `reset` deletes all rules and restores defaults, which clears the changes from this lab. Both require `sudo`. Verification: `sudo ufw status verbose` should report `Status: inactive`. Because `ufw reset` may prompt for confirmation, answer yes. Finally, shut down the VM and restore the `pre-firewall` snapshot so the machine is exactly as it was. Do not leave a default-deny firewall in place unless you intend to keep managing it.

## Questions

1. What is the difference between a host firewall and a network firewall?
2. Why is default-deny safer than default-allow?
3. How does a stateful firewall allow reply traffic without explicit inbound rules?
4. Why should the SSH rule be restricted to a single source address?
5. Describe the recovery path if enabling the firewall blocks your SSH access.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [Ubuntu Server Documentation: Firewalls / UFW](https://documentation.ubuntu.com/server/) — Canonical. Accessed 2026-11-23.
- [ufw(8) — Linux manual page](https://man7.org/linux/man-pages/man8/ufw.8.html) — Linux man-pages project. Accessed 2026-11-23.
- [nftables documentation](https://wiki.nftables.org/) — netfilter project. Accessed 2026-11-23.
- [NIST SP 800-123: Guide to General Server Security](https://doi.org/10.6028/NIST.SP.800-123) — NIST, 2008. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
