---
title: "Create a Patch Inventory Report"
aliases:
  - Patch Inventory Report Lab
  - Patch Status Deliverable
tags:
  - system-security
  - patch-management
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Create a Patch Inventory Report

> [!info]+ Key idea
>
> A patch inventory turns scattered command output into a decision-ready document. This lab automates collection from several owned lab VMs, combines it with manual verification notes, and produces a Markdown report that states exactly which hosts are current, which need a reboot, and which need attention.

> [!warning]+ Authorisation boundary
>
> Work only on owned virtual machines on an internal or host-only network. Never scan public IP addresses and never modify a system without written authorisation. All addresses, hostnames, and credentials here are private lab values.

## Lab Title

Create a Patch Inventory Report — producing a repeatable patch-status deliverable for a small owned virtual lab.

## Objective

By the end of this lab you will be able to:

1. Collect hostname, OS, kernel, and package-version data with a small Bash script.
2. Combine automated evidence with manual findings from earlier labs.
3. Distinguish installed version from active version in a report.
4. Present results in tables that a reader can scan quickly.
5. State the scope, method, limitations, and date of the report.
6. Verify that every reported claim has a command behind it.

This lab is the reporting output of the patch lifecycle in [[Patch-Lifecycle]] and supports [[Patch-Compliance]] and [[Asset-Inventory]]. Its structure also prepares you for the vulnerability remediation report later in this module.

## Difficulty Level

Intermediate. You will write and run a modest script, then exercise judgement about what the data means.

## Required Knowledge

Review these notes first:

- [[Asset-Inventory]] — what fields make an inventory useful.
- [[Patch-Compliance]] — how patch state is measured against a standard.
- [[Patch-Verification]] — the evidence rules you already applied.
- [[Vulnerability-Reporting]] — general report structure and audience awareness.

## Required Tools

- Three owned VMs on a host-only or internal network: `lab-ctrl` (`192.168.56.10`), `lab-pkg` (`192.168.56.22`), and `lab-ssh` (`192.168.56.20`).
- SSH access with the dummy account `labuser` / `P@ssw0rd-Lab-Only`.
- `bash`, `ssh`, `dpkg-query`, `uname`, `apt`, and a text editor.
- Outputs from [[Inspect-Installed-Packages]], [[Identify-Outdated-Packages]], and [[Verify-Installed-Patch-Versions]].

## Lab Environment

| Role | Hostname | Address | Operating system |
|---|---|---|---|
| Control VM | `lab-ctrl` | `192.168.56.10` | Ubuntu 24.04 LTS |
| Patch VM | `lab-pkg` | `192.168.56.22` | Ubuntu 24.04 LTS |
| SSH VM | `lab-ssh` | `192.168.56.20` | Ubuntu 24.04 LTS |
| Network | — | `192.168.56.0/24` | Host-only, no bridge |

The control VM runs the collector against the other two VMs. Nothing outside `192.168.56.0/24` is contacted.

## Network and System Architecture

```mermaid
flowchart LR
    CTRL["lab-ctrl (collector)"] -->|"read-only SSH"| PKG["lab-pkg"]
    CTRL -->|"read-only SSH"| SSH["lab-ssh"]
    PKG --> CSV["Collected host data"]
    SSH --> CSV
    CSV --> MD["Markdown patch inventory report"]
    MANUAL["Manual verification notes"] --> MD
```

Only the collector initiates connections, and it uses a read-only lab account. The report combines machine-collected fields with manual notes, because a script can report a version but cannot judge whether a service is healthy.

## Safety Requirements

> [!warning]+ Isolate and snapshot first
>
> Use an isolated VM on a host-only or internal network. Take a snapshot before any configuration change. Do not use production systems.

Specific rules for this lab:

- Never scan public IP addresses or unauthorised systems.
- The collector uses read-only commands. Do not extend it to change packages in this lab.
- Store the report inside the lab. It describes your systems and should not be published.
- Use only the dummy credentials above. In a real environment use a dedicated read-only service account and a key, never a shared password.

## Initial System State

`lab-ctrl` has SSH access to both targets. `lab-pkg` has the updates from the previous labs applied, with one pending kernel reboot. `lab-ssh` was hardened in [[Secure-SSH-Configuration-Review]] and is fully up to date. Both targets report the hostnames in the environment table. A snapshot exists for each VM.

## Step-by-Step Procedure

1. Confirm SSH access to each target.
2. Write a small collector script that runs read-only commands remotely.
3. Run it against both targets and save the raw output.
4. Manually collect the kernel-reboot note and any caveats.
5. Compose a Markdown report with scope, method, summary, detail tables, and limitations.
6. Verify each table cell has supporting evidence.
7. Present the report and clean up temporary keys or files.

## Commands and Scripts

Test access:

```bash
ssh labuser@192.168.56.22 'hostname && whoami'
```

A small collector script. Every command inside is read-only. The `-o BatchMode=yes` option avoids hanging on a password prompt in automation; in this lab you can use an SSH key or omit it and type the dummy password:

```bash
#!/usr/bin/env bash
# Save as ~/collect-patch.sh and run: bash ~/collect-patch.sh 192.168.56.22
set -euo pipefail
HOST="$1"
ssh -o BatchMode=yes -o ConnectTimeout=5 "labuser@${HOST}" bash -s <<'REMOTE'
  . /etc/os-release
  printf 'host=%s\n' "$(hostname)"
  printf 'ip=%s\n' "$(hostname -I | awk '{print $1}')"
  printf 'os=%s\n' "$PRETTY_NAME"
  printf 'kernel_running=%s\n' "$(uname -r)"
  printf 'kernel_latest_installed=%s\n' \
    "$(dpkg -l | grep -E '^ii +linux-image-[0-9]' | awk '{print $3}' | sort -V | tail -n 1)"
  printf 'upgradable_count=%s\n' "$(apt list --upgradable 2>/dev/null | tail -n +2 | wc -l)"
  printf 'held=%s\n' "$(apt-mark showhold | tr '\n' ',')"
  dpkg-query -W -f='pkg=${binary:Package} ver=${Version}\n' \
    openssh-server libc6 nginx 2>/dev/null
REMOTE
```

`sort -V` sorts versions using version-aware ordering, which handles strings like `6.8.0-47-generic` correctly. `tr '\n' ','` turns a multi-line list of held packages into one comma-separated line for a table cell.

Run it:

```bash
bash ~/collect-patch.sh 192.168.56.22 | tee ~/lab-pkg-patch.txt
bash ~/collect-patch.sh 192.168.56.20 | tee ~/lab-ssh-patch.txt
```

## Expected Output

Illustrative raw output from the collector:

```text
# Example output on Ubuntu 24.04 (illustrative)
host=lab-pkg
ip=192.168.56.22
os=Ubuntu 24.04 LTS
kernel_running=6.8.0-45-generic
kernel_latest_installed=6.8.0-47-generic
upgradable_count=0
held=
pkg=openssh-server ver=1:9.6p1-3ubuntu13.6
pkg=libc6 ver=2.35-0ubuntu3.8
pkg=nginx ver=1.24.0-2ubuntu7.4
```

Sample report you should produce, using invented hostnames and versions for illustration:

```text
# Patch Inventory Report — Module 8 Lab Network

Date: 2026-11-23
Scope: three owned VMs on 192.168.56.0/24 (host-only)
Method: read-only SSH collection plus manual verification

# Summary

| Host | OS | Upgradable | Kernel active | Status |
|---|---|---|---|---|
| lab-ctrl | Ubuntu 24.04 LTS | 0 | Yes | Current |
| lab-pkg | Ubuntu 24.04 LTS | 0 | No | Reboot required |
| lab-ssh | Ubuntu 24.04 LTS | 0 | Yes | Current |

# Package detail (illustrative versions)

| Host | openssh-server | libc6 | nginx |
|---|---|---|---|
| lab-ctrl | 1:9.6p1-3ubuntu13.6 | 2.35-0ubuntu3.8 | not installed |
| lab-pkg | 1:9.6p1-3ubuntu13.6 | 2.35-0ubuntu3.8 | 1.24.0-2ubuntu7.4 |
| lab-ssh | 1:9.6p1-3ubuntu13.6 | 2.35-0ubuntu3.8 | not installed |

# Limitations

- Held packages are listed separately and were none in this run.
- A zero upgradable count assumes APT metadata was refreshed on 2026-11-23.
- "Kernel active" compares `uname -r` with the newest installed image.
```

## Technical Explanation

A good status report separates facts from judgements. The collector supplies facts: hostname, IP, OS, running kernel, newest installed kernel, upgradable count, holds, and selected package versions. The analyst supplies judgements: whether a host is current, whether a reboot is required, and what the exceptions mean. Mixing the two without labels is how reports become misleading.

Version-aware sorting matters because package and kernel versions are not plain numbers. `sort -V` understands that `6.8.0-47` comes after `6.8.0-45`, while a lexical sort would be confused by other digit widths. The report compares the running kernel from `uname -r` with the newest installed image; if they differ, the host is not fully patched even though `apt list --upgradable` is empty.

The summary table answers the reader's first question in seconds: which hosts need action? The detail table supports it with exact versions. Limitations are not filler: they tell the reader what the data cannot prove. For example, a zero upgradable count depends on fresh metadata, and a held package would not appear in the count. Stating this is honest and prevents false assurance, a theme reinforced in [[Patch-Compliance]].

A collector like this scales poorly to hundreds of hosts without a configuration-management system, which is the enterprise context of [[Patch-Management-Automation]]. In this lab the point is to understand each field, not to build a production scanner.

## Verification Procedure

1. Re-run the collector on `lab-pkg` and confirm the output matches the detail table.
2. On `lab-pkg`, run `uname -r` and the `dpkg -l` kernel command again and confirm the reboot note is still correct.
3. Compare each `pkg=` line with `dpkg-query -W -f='${Version}'` run locally on that host.
4. Confirm the report names the scope, date, method, and limitations.
5. Ask a peer to read the report and state which host needs action; if they cannot answer quickly, simplify the summary table.

## Common Errors

- Reporting a host as current without checking whether the newest kernel is actually running.
- Using a lexical sort for versions, which can rank `6.8.0-9` above `6.8.0-47`.
- Hardcoding credentials into a script that might be shared; use an SSH key and a read-only account.
- Omitting the limitations section, so readers assume the report proves more than it does.
- Forgetting to record the date, making a later reader unsure whether findings are current.

## Troubleshooting

If `BatchMode=yes` causes an authentication failure, set up a lab SSH key or temporarily use an interactive session; do not disable host-key checking as a shortcut. If `dpkg-query` prints no lines for a package, that package is not installed, which is a legitimate fact to record as `not installed`. If `apt list --upgradable` emits warnings on stderr, the `2>/dev/null` in the script keeps the output clean, but you should inspect those warnings once manually. If two collectors disagree about a hostname, verify you targeted the intended IP.

## Security Observations

Reports are security artefacts. They reveal operating systems, versions, and network layout, so keep them inside the lab and share only with people who need them. The habit of pairing a fact with its evidence is what makes a report defensible: anyone can rerun the command and check the claim. This same discipline is required in the final practical assessment in the learning plan, where every claim must be backed by output. Reporting also closes the loop between patch management and vulnerability management, because a remediation report later in this module will use the same tables to show before and after states.

## Cleanup Procedure

1. Remove `~/collect-patch.sh`, `~/lab-pkg-patch.txt`, and `~/lab-ssh-patch.txt` if you do not need them, or move them into a lab evidence folder.
2. Remove any temporary SSH key you created for the collector, and confirm the lab account password was not written into a file.
3. Keep the final report as your deliverable.
4. Confirm all three VMs remain on the host-only network and no firewall or SSH setting was changed.

## Questions

1. Why should a report separate collected facts from analyst judgements?
2. What does a difference between `uname -r` and the newest installed kernel image prove?
3. Why is `sort -V` better than a plain alphabetical sort here?
4. Name two limitations that belong in a patch status report.
5. How does this report support a later vulnerability remediation report?

## References

- [Ubuntu Server Documentation: Package management](https://documentation.ubuntu.com/server/how-to/software/package-management/) — Canonical, current. Accessed 2026-11-23.
- [dpkg-query manual page](https://man7.org/linux/man-pages/man1/dpkg-query.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [OpenSSH ssh manual page](https://man.openbsd.org/ssh.1) — OpenBSD/OpenSSH project, current. Accessed 2026-11-23.
