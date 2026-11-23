---
title: Linux Security Audit with Lynis
aliases:
  - Lynis Audit Lab
  - Linux Host Security Audit Lab
tags:
  - system-security
  - security-auditing
  - lynis
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Linux Security Audit with Lynis

> [!info]+ Key idea
>
> Lynis is a read-only security auditing tool for Linux and Unix-like systems. It checks hundreds of settings across the host and reports warnings, suggestions, and a hardening index so you can measure posture, fix the highest-value items, and measure again.

## Lab Title

Linux Security Audit with Lynis — running a host-based audit, interpreting warnings and suggestions, applying one safe hardening change, and measuring the difference.

## Objective

By the end of this lab you will be able to:

1. Explain what a host-based security audit does and how it differs from a network scan.
2. Install and run Lynis safely in a local VM.
3. Read a Lynis report: hardening index, warnings, suggestions, and test details.
4. Apply one low-risk hardening change and re-run the audit to measure improvement.
5. Parse the report with a small script and clean up all lab artifacts.

The audit concepts are introduced in [[Security-Assessment-Fundamentals]] and [[Configuration-Auditing]]; the baseline mindset comes from [[CIS-Benchmarks]] and [[Security-Baseline-Validation]].

## Difficulty Level

Beginner to intermediate. Basic Linux administration and comfort reading command output are enough.

## Required Knowledge

You should understand:

- The difference between a security control being present and being correctly configured.
- What `sudo` privileges are and why an audit needs them for full coverage.
- What SSH, a firewall, and file permissions are at a basic level.
- The idea of a hardening index (a score summarizing how many checks passed).

## Required Tools

- An Ubuntu 24.04 LTS VM (also works on Debian stable and Rocky Linux 9 with small differences).
- Lynis from the official source (CISOFY). Install from the vendor repository or an official release tarball; avoid unverified third-party packages.
- `sudo` access on the lab VM.
- A text editor and a text-processing tool such as `awk` or `grep`.
- A VM snapshot taken before the lab.

Lynis is an auditing tool: by default it does not modify the system. That makes it safe to run in a lab and a good first assessment exercise.

## Lab Environment

> [!warning]+ Isolate the lab
>
> Run only in a local VM you own, on a host-only or internal network. Take a snapshot first. Use a lab-only account with a dummy password. Do not audit a production host or a system you do not own, and do not publish the reports, which describe your host's weaknesses.

Assumed environment:

- OS: Ubuntu 24.04 LTS.
- User: `labuser` with `sudo` rights in the VM.
- Network: `192.168.56.0/24` host-only, VM address `192.168.56.40` (illustrative).
- Lynis version: current stable release at time of lab (record the exact version with `lynis --version`).

## Network and System Architecture

Lynis runs entirely on the local host. It reads configuration files, command output, and kernel interfaces, then writes a report. No network scanning is involved.

```mermaid
flowchart LR
    A["Lynis audit system"] --> B["OS and kernel checks"]
    A --> C["SSH, firewall, services"]
    A --> D["Files, permissions, accounts"]
    A --> E["Logging and time sync"]
    B --> F["lynis.log + lynis-report.dat"]
    C --> F
    D --> F
    E --> F
    F --> G["parse-report.sh<br/>warnings and suggestions"]
    G --> H["One safe hardening change"]
    H --> A
```

The left side is the tool, the middle groups are the check categories, and the right side shows the loop: audit, interpret, fix one item, audit again. That loop is the core of [[Hardening-Methodology]].

## Safety Requirements

- Use an isolated VM with a snapshot. Never audit production without authorisation.
- Run Lynis in audit mode; do not use any option that applies changes automatically.
- Treat reports as sensitive: they list weaknesses. Keep them inside the VM.
- Choose only a low-risk hardening change for this lab, and verify you can reverse it.
- If you change an SSH or firewall setting, keep an existing session open and have a rollback command ready; a mistake can lock you out or interrupt access.
- Use dummy credentials only.

## Initial System State

Start from a clean Ubuntu 24.04 VM with a host-only adapter and a standard user with `sudo`. Confirm identity and OS:

```bash
# Purpose: confirm the host and user before auditing.
whoami
lsb_release -a 2>/dev/null || cat /etc/os-release
ip -br addr
```

Install Lynis from the official CISOFY repository. The exact repository setup can change, so prefer the official documentation; a typical sequence is:

```bash
# Purpose: install Lynis from its official repository (verify current instructions).
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
curl -fsSL https://packages.cisofy.com/keys/cisofy-software-public.key \
  | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/cisofy-software-public.gpg
echo "deb [signed-by=/etc/apt/trusted.gpg.d/cisofy-software-public.gpg] https://packages.cisofy.com/community/lynis/deb/ stable main" \
  | sudo tee /etc/apt/sources.list.d/cisofy-lynis.list
sudo apt-get update
sudo apt-get install -y lynis
lynis --version
```

Each line has a role: `apt-get update` refreshes package metadata; the `curl | gpg --dearmor` pipeline imports the vendor signing key so packages can be verified; the `echo | tee` writes the repository definition; the final install adds the tool. If your VM cannot reach the repository, use an official release tarball from `https://cisofy.com/downloads/lynis/` instead of an unverified mirror. Record the version reported by `lynis --version`.

## Step-by-Step Procedure

1. Run a full local audit with elevated privileges.
2. Locate and read the report files.
3. Use a helper script to extract warnings and suggestions.
4. Select one low-risk suggestion and apply it.
5. Re-run the audit and compare hardening indices.
6. Restore or keep the change deliberately, then clean up.

## Commands and Scripts

Run the audit. `--quick` reduces wait time; omit it for a deeper run when you have time:

```bash
# Purpose: perform a read-only host audit and save the report.
# sudo is needed for full visibility into privileged files and settings.
sudo lynis audit system --quick 2>&1 | sudo tee /var/log/lynis-lab-run.txt
```

`audit system` selects a full system audit rather than a single category. `--quick` skips some time-consuming tests. `2>&1` combines standard error and standard output so nothing is missed, and `tee` saves a copy. Lynis writes its structured results to `/var/log/lynis-report.dat` and verbose detail to `/var/log/lynis.log`.

Parse the report with a small read-only script. Save as `parse-report.sh`:

```bash
#!/usr/bin/env bash
# parse-report.sh — extract key results from a Lynis report. Read-only.
set -euo pipefail

REPORT="${1:-/var/log/lynis-report.dat}"

# Line 1: fail early if the report is missing or unreadable.
if [[ ! -r "$REPORT" ]]; then
    echo "Cannot read $REPORT" >&2
    exit 1
fi

# Line 2: print the hardening index reported by Lynis.
echo "--- Hardening index ---"
grep '^hardening_index\[\]=' "$REPORT" | cut -d= -f2 || true

# Line 3: list warnings with their test identifiers.
echo -e "\n--- Warnings ---"
grep '^warning\[\]=' "$REPORT" | cut -d= -f2- || true

# Line 4: list suggestions, which are lower-severity improvements.
echo -e "\n--- Suggestions ---"
grep '^suggestion\[\]=' "$REPORT" | cut -d= -f2- || true

# Line 5: show installed packages of interest, if Lynis detected them.
echo -e "\n--- Installed packages detected ---"
grep '^installed_package\[\]=' "$REPORT" | cut -d= -f2- | head -n 20 || true
```

Explanation: `set -euo pipefail` makes the script fail safely. The `grep | cut` pattern selects lines with a given Lynis key and removes the key, leaving the value. `|| true` prevents a key that is absent from aborting the script. The default report path is `/var/log/lynis-report.dat`, but an argument can override it, which is useful for comparing two runs if you copy the first report aside.

```bash
# Purpose: make the parser executable and summarise the first audit.
chmod u+x parse-report.sh
sudo ./parse-report.sh /var/log/lynis-report.dat | tee audit-before.txt
```

Now choose one low-risk improvement. A safe example is enabling a time-sync client if Lynis suggests it; time synchronisation matters for reliable logs (see [[Time-Synchronization]]). Another is removing a world-writable permission on a lab file. Avoid changing SSH or firewall settings in this introductory lab unless you have a rollback plan and an open session.

Illustrative remediation for a suggested time-sync item:

```bash
# Purpose: apply one low-risk suggestion - enable systemd time synchronisation.
# Rollback: sudo timedatectl set-ntp false
sudo timedatectl set-ntp true
timedatectl status
```

Re-run the audit and parse the new report:

```bash
# Purpose: measure the effect of the change with the same audit.
sudo lynis audit system --quick 2>&1 | sudo tee /var/log/lynis-lab-run2.txt
sudo ./parse-report.sh /var/log/lynis-report.dat | tee audit-after.txt
diff -u audit-before.txt audit-after.txt || true
```

`diff -u` shows what changed between the two summaries; `|| true` prevents a non-zero status (which simply means "files differ") from interrupting the lab.

## Expected Output

Illustrative console excerpt from an audit:

```text
# Example output (illustrative; real results depend on the VM)
  [+] Initializing program
  ------------------------------------
  Detecting OS...                                     [ DONE ]

  ------------------------------------
  System checks
  ------------------------------------
  [PASS]  Check running processes                     [ OK ]
  [WARNING] Check NTP daemon                          [ NOT FOUND ]

  Lynis security scan details:
  Hardening index : 68 [############----]
  Tests performed : 245
  Warnings        : 1
  Suggestions     : 12
```

Illustrative parser output:

```text
# Example output (illustrative)
--- Hardening index ---
68
--- Warnings ---
NTP daemon not found
--- Suggestions ---
Install a NTP daemon to keep the system time in sync
```

After enabling time sync and re-running, the hardening index should be equal or slightly higher and the NTP warning should disappear. Do not expect a large jump: Lynis scoring reflects many checks, and one change is one check.

## Technical Explanation

A host-based audit examines the configuration of one machine: its accounts, services, permissions, logging, network settings, and installed software. This is different from a network vulnerability scan, which tests services over the network from outside. Both are needed; the host audit sees local settings a scanner cannot, such as password policy or file permissions. [[Security-Assessment-Fundamentals]] compares these approaches.

Lynis works by running a large set of tests, each identified by a code such as AUTH- or SSH-. Each test returns a status (pass, warning, suggestion, or not applicable) and may add a finding to the structured report file. The hardening index is a weighted summary of results; it is useful for tracking change over time but should not be treated as an absolute security grade. A high score with a critical misconfiguration is still a problem, which is why the warnings deserve more attention than the number.

The structured report uses simple `key=value` lines such as `warning[]=...`, which is why a few lines of `grep` and `cut` can extract the important parts. That makes Lynis easy to integrate into automation later; see [[Automate-Security-Checks]].

Limitations matter. Lynis checks what it can observe with the privileges it has: an unprivileged run misses protected settings, which is why `sudo` is used. It also does not exploit anything, so a passing check does not prove the control works under attack. And like any rule-based tool, it needs interpretation: a warning about a service may be acceptable if the service is intentional and documented.

## Verification Procedure

Confirm the audit actually ran and produced fresh files:

```bash
# Purpose: verify report files exist and were written recently.
ls -l /var/log/lynis.log /var/log/lynis-report.dat
sudo tail -n 20 /var/log/lynis.log
```

Check the specific change you made. For the time-sync example:

```bash
# Purpose: confirm the hardening change is active.
timedatectl status | grep -E 'System clock synchronized|NTP service'
```

`System clock synchronized: yes` and `NTP service: active` confirm the change. Compare the two saved summaries with `diff -u audit-before.txt audit-after.txt`; the targeted warning should be gone. If the index did not move, that is acceptable—record the observation honestly rather than manufacturing a change.

## Common Errors

- `lynis: command not found`: the repository was not configured or the install failed. Recheck the vendor instructions and `apt-cache policy lynis`.
- Unauthorized or permission-denied results in the report: Lynis was run without `sudo`. Re-run elevated.
- GPG key or repository errors during install: the vendor key URL or repository line may have changed. Consult the official CISOFY documentation rather than disabling signature checking.
- Parser prints nothing: the report path may differ by version. Locate it with `sudo find /var/log -name 'lynis*'` and pass the correct path.
- No hardening index change after a fix: index weighting may not reflect that specific test, or the audit was cached. Check the warning list rather than only the number.

## Troubleshooting

If a check is reported as unknown, inspect `/var/log/lynis.log` for the test code and the reason. To speed up repeated runs, keep `--quick`; to deepen a specific area, use `lynis show tests` and audit a single category once you are comfortable. If a package installation fails because the VM has no network route, use the offline tarball from the vendor and run `./lynis audit system` from the extracted directory. Never download Lynis from an untrusted mirror.

## Security Observations

The value of an audit is not the score but the conversation it starts. Each warning or suggestion should be triaged: is the item relevant to this host's role, what is the risk if left unchanged, and what is the cost and risk of changing it? That decision process is the heart of [[Hardening-Methodology]] and is expanded in [[Attack-Surface-Reduction]].

Link the findings back to the baselines in [[CIS-Benchmarks]]: Lynis gives a broad sweep, while a CIS benchmark gives prescriptive settings for a specific platform. Using both is common practice. Keep the audit loop regular, because configuration drifts over time as software is installed and settings change; [[Configuration-Drift]] explains why.

## Cleanup Procedure

```bash
# Purpose: remove lab-generated files from the VM.
cd ~
rm -f parse-report.sh audit-before.txt audit-after.txt
sudo rm -f /var/log/lynis-lab-run.txt /var/log/lynis-lab-run2.txt
```

Decide whether to keep the hardening change. To keep it, do nothing further. To reverse the illustrative time-sync change:

```bash
# Purpose: roll back the illustrative hardening change.
sudo timedatectl set-ntp false
```

If you installed Lynis only for this lab and want the exact original state, remove it with `sudo apt-get remove -y lynis` and revert to the pre-lab snapshot. Note that Lynis itself is harmless to leave installed.

## Questions

1. How does a host-based audit differ from a network vulnerability scan, and why do you need both?
2. What does the hardening index measure, and why should warnings matter more than the number?
3. Why is Lynis run with `sudo` for a full audit?
4. Explain the `grep '^warning\[\]=' | cut -d= -f2-` pattern in the parser.
5. Give two reasons a suggestion from Lynis might be deliberately left unimplemented.

## References

- [Lynis documentation](https://cisofy.com/documentation/lynis/) — CISOFY, current. Accessed 2026-11-23.
- [Lynis downloads](https://cisofy.com/downloads/lynis/) — CISOFY, current. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [Ubuntu Server Documentation: time synchronization](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [systemd timedatectl documentation](https://www.freedesktop.org/software/systemd/man/latest/timedatectl.html) — freedesktop.org, current. Accessed 2026-11-23.
