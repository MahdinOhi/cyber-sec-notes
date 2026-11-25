---
title: Troubleshooting Guide Template
aliases:
  - Troubleshooting Guide Template
  - Tool Debugging Template
tags:
  - template
  - troubleshooting
  - linux
  - ethical-hacking
type: template
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Troubleshooting Guide Template

> [!info]+ Key idea
> A troubleshooting guide turns a symptom into a diagnosed cause and a verified fix using a repeatable method, a symptom table, staged checks, and an explicit record of what was changed. This template provides that structure with realistic examples so every debugging note in the domain reads the same way.

> [!warning]+ Authorized scope
> Apply troubleshooting only inside your own lab VM or container. Do not try to bypass access controls, disable security tooling on a shared machine, or restart services you do not own. A fix that widens scope is not a fix.

## 1. Purpose of this template

Learners often debug by guessing. They change three settings at once, the problem disappears, and they never learn which change mattered. A troubleshooting guide replaces guessing with method. It starts from an observable symptom, narrows the cause with staged checks, applies one change at a time, and verifies the result.

The template also protects the lab. Many security tools need privileges, bind ports, or load kernel modules. A careless fix can break the VM or silently disable a control that a later lab depends on. By recording the environment, the symptom, the cause, and the change, the guide keeps the lab recoverable and makes the fix repeatable.

Finally, a troubleshooting guide states what it does not cover. A note about a failed packet capture is not a general networking course. Pointing to the authoritative note for deeper theory avoids duplicating content from other parts of the vault.

## 2. When to use this template

Use this template for a note whose main subject is a failure: a tool that will not start, a command that returns an unexpected result, a capture that sees no traffic, a scan that finds no hosts, a script that exits early, or a service that will not accept connections. Use it for one tool or a tightly related group of symptoms.

Do not use this template for an installation procedure, which uses [[Installation-Guide-Template]]. Do not use it for a lab, which uses [[Practical-Lab-Template]]. If the note is mostly a list of command options, it is a [[Command-Reference-Template]] instead.

## 3. The template structure

The block below is a complete worked skeleton using a packet capture failure as the worked subject. Keep the headings and order.

```text
# Troubleshooting: tcpdump Captures No Packets

> [!info]+ Key idea
> <One sentence naming the symptom and the most likely cause.>

> [!warning]+ Authorized use only
> Troubleshoot only in your own lab VM and do not widen capture scope.

## 1. Symptom
Running tcpdump on the lab interface produces no packets even though the target
VM is generating traffic.

## 2. Environment
Operating system: Ubuntu 24.04 lab VM.
Tool version: tcpdump 4.99.x.
Interface: enp0s8 on host-only network 192.168.56.0/24.
Privileges: command run with sudo.

## 3. Expected versus observed
Expected: ARP and TCP frames from the lab segment.
Observed: zero packets captured and the process exits only on interrupt.

## 4. Safety before changes
Take a VM snapshot. Do not switch the interface to promiscuous mode on a shared
network. Do not disable any firewall rule outside the lab.

## 5. Diagnostic method
1. Confirm the interface name.
2. Confirm link status.
3. Confirm traffic exists from the peer.
4. Confirm the capture filter is not excluding everything.
5. Confirm privileges.

## 6. Checks and commands
ip link show
ip -br addr
sudo tcpdump -D
sudo tcpdump -i enp0s8 -c 5 -n

## 7. Symptom to cause table
| Symptom | Likely cause | First check |
| No packets at all | Wrong interface | tcpdump -D |
| Only outgoing packets | Switch isolation or filter | check display filter |
| Permission denied | Missing privileges | id and sudo |

## 8. Most likely root cause
The interface selected was the NAT adapter rather than the host-only adapter,
so the lab traffic never crossed the captured interface.

## 9. Fix
Run the capture on enp0s8, the host-only interface, with sudo.

## 10. Verification
After the fix, tcpdump shows ARP and TCP frames within five packets. A second
terminal confirms the peer is still reachable.

## 11. If the fix fails
Document the exact error, restore the snapshot, and repeat the diagnostic method
from step one. Do not apply additional changes at the same time.

## 12. Prevention
Record interface names in the lab setup note and label virtual adapters clearly.

## 13. What was not checked
Other virtualization platforms and wireless captures were not tested.

## References
<sources with title, organisation, URL, version or date, Accessed 2026-11-25>
```

## 4. How to fill each section

### 4.1 Symptom, environment, and expected versus observed

Write the symptom as a learner would experience it, for example a tool that produces no output or an error string. Environment records the operating system, tool version, interface or target, and privilege level. Expected versus observed is a short comparison that makes the failure concrete. A guide that skips this comparison tends to drift into general theory.

### 4.2 Safety before changes

This section comes before any command that changes state. It requires a snapshot, reminds the reader not to widen capture or scan scope, and forbids disabling security controls on shared machines. In a lab that uses a vulnerable VM, it also says not to apply the fix to the host machine. Safety here is not decoration; it prevents a debugging session from becoming an incident.

### 4.3 Diagnostic method and checks

The method is a numbered sequence of narrow checks. Each check isolates one possible cause. The order moves from cheap and harmless to more involved: confirm the name, confirm the link, confirm traffic exists, confirm the filter, confirm privileges. Checks and Commands lists the exact commands with a one-line purpose. Explain each command in the note body, including its flags and expected output. Do not suggest a change until the checks have narrowed the cause.

### 4.4 Symptom to cause table and root cause

The table is the part learners scan first, so use realistic symptom text and exact error strings where possible. Each row has a likely cause and the first check that confirms or eliminates it. The root cause section states which explanation fit the evidence in this case. Avoid listing every possible cause in prose; the table does that job.

### 4.5 Fix, verification, and failure path

Apply one change at a time. The Fix section names that single change and the exact command. Verification uses an independent check, such as seeing frames within a small packet count or confirming reachability from a second terminal. If the fix fails, the guide says to document the error, restore the snapshot, and restart the method rather than stacking changes. Prevention records how to avoid the problem in future labs. The final section states what was not checked.

## 5. Worked example

The skeleton above is already a filled guide. Its strength is the ordering: safety comes before changes, checks come before the fix, and verification comes after. The symptom table uses the exact phrase "permission denied," which is what a learner would actually see, and the root cause is stated as a single explanation rather than a list.

When adapting it, keep the method narrow. If your subject is a scan that finds no hosts, the checks might confirm the target address, the network mode, and the firewall state. If your subject is a script that exits early, the checks might confirm the shebang, line endings, and exit status. The structure stays the same.

A short Mermaid flowchart can show the branching method when several causes are plausible. Keep node labels short and quoted, and avoid semicolons inside any node.

```mermaid
flowchart TD
    n54["Symptom observed"] --> n55["Snapshot taken"]
    n56["Snapshot taken"] --> n57["Narrow checks"]
    n58["Narrow checks"] --> n59["Cause identified"]
    n60["Cause identified"] --> n61["One change"]
    n62["One change"] --> n63["Verify"]
    n64["Verify"] --> n65["Document"]
```

## 6. Common mistakes to avoid

The most common mistake is suggesting several changes at once, which destroys the evidence. The second is omitting the safety section. A third is writing a symptom table with vague causes that do not map to checks. A fourth is skipping verification. A fifth is claiming a fix works on platforms that were not tested. Finally, do not duplicate full protocol theory from other domains; link to it by path instead.

## 7. Safety and ethics reminder

Begin with the authorized lab reminder and repeat it before any command that changes state. Warn the reader not to widen a capture filter, disable a firewall, or restart a service outside the lab. If a troubleshooting step would change a security control, give a lab-only alternative. Link to [[Installation-Guide-Template]] for setup problems and to [[Command-Reference-Template]] for option details.

## Choosing checks that actually narrow the cause

A good diagnostic sequence works like a narrowing funnel. The first checks confirm the basics: the file exists, the interface name is correct, the tool is on the path, and the target address is what you think it is. These checks are cheap and harmless, and they eliminate a surprising share of failures. Later checks examine configuration, privileges, and version specific behaviour. If a later check passes while the symptom remains, go back and re-read the early evidence rather than inventing a new theory. Beginners often skip the basics and spend an hour on an exotic explanation for a typo.

Write each check so it produces a clear yes or no. A command that prints a long verbose dump without a decision rule is not useful in a troubleshooting guide. Say what a good result looks like and what a bad result means. For example, a command that lists interfaces should be followed by a sentence stating which adapter belongs to the host-only network and why the NAT adapter will not show the lab traffic. That turns output into a decision.

Restore points are part of the method. Record the snapshot taken before changes and the state to return to if a fix fails. If a change touches a service, note the original configuration value so it can be put back. If a change touches a firewall, state that it applies only to the lab VM and must not be copied to a shared machine. A guide that ignores reversal encourages a learner to keep changing things until something works, which is how environments become unreliable.

## Pre-save validation checklist

Confirm Symptom is written as an observable problem and that Environment names the operating system, tool version, and privilege level. Check that Safety before changes appears before any state-changing command. Verify that each check in the method has a decision rule and that the symptom table maps real messages to likely causes. Check that Fix applies one change and that Verification uses an independent command. Confirm Limitations records untested platforms and that every reference ends with Accessed 2026-11-25.

A final check is to read the guide as if you had never seen the lab. Ask whether the symptom is specific enough to search for, whether every command tells you what a good result looks like, and whether the fix can be undone. If two different causes could produce the same symptom, make sure the table gives a distinguishing check for each. Remove any suggestion that a reader should disable a security control on a machine they do not own. A troubleshooting guide that leaves the environment understood and recoverable has done its job, even when the answer turns out to be simple.

## References

- Linux man-pages project — Linux Kernel Organization, current. https://www.kernel.org/doc/man-pages/. Accessed 2026-11-25.
- tcpdump man page — tcpdump.org, current. https://www.tcpdump.org/manpages/tcpdump.1.html. Accessed 2026-11-25.
- Wireshark User Guide — Wireshark Foundation, current. https://www.wireshark.org/docs/wsug_html_chunked/. Accessed 2026-11-25.
- Nmap Reference Guide — Nmap Project, current. https://nmap.org/book/man.html. Accessed 2026-11-25.
- Ubuntu Documentation — Canonical, current. https://help.ubuntu.com/. Accessed 2026-11-25.
- Kali Linux Documentation — Offensive Security, current. https://www.kali.org/docs/. Accessed 2026-11-25.
- Bash Reference Manual — Free Software Foundation, current. https://www.gnu.org/software/bash/manual/. Accessed 2026-11-25.
- Python Documentation — Python Software Foundation, current. https://docs.python.org/3/. Accessed 2026-11-25.
