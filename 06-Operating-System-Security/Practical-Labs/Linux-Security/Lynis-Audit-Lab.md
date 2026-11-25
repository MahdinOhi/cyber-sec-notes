---
title: Lynis Audit Lab
aliases:
  - Lynis Audit Lab
  - Linux Security Audit Lab
tags:
  - operating-system-security
  - linux-security
  - auditing
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Lynis Audit Lab

> [!info]+ Key idea
>
> Lynis is a host auditing tool that checks a Linux system against security best practices and produces a hardening index. This lab runs it in a disposable VM, explains how to read the report, applies one recommended fix, and re-runs the scan to measure the change.

## Title and Objective

This lab is called Lynis Audit Lab. The objective is to understand how to run and interpret a host security audit in an isolated Ubuntu virtual machine. You will install Lynis, run a local audit, read the warnings and suggestions, apply one low-risk fix, and compare the result. You will not apply every recommendation, and you will not run the tool on the host.

The theory behind this lab is in [[Lynis]] and [[CIS-Benchmarks-Linux]]. It brings together ideas from [[Linux-Hardening-Lab]] and [[SSH-Hardening-Lab]].

## Difficulty

Intermediate. You should be comfortable with `sudo` and reading configuration files.

## Learning Outcomes

After you finish this lab you can:

1. Explain what a host audit tool checks and what a hardening index means.
2. Install and run Lynis locally in a VM.
3. Read warnings, suggestions, and the test details in the report.
4. Apply one low-risk recommendation and verify it.
5. Explain the limits of an automated audit.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine named `lynis-vm` with a snapshot named `lynis-clean`.
- Ability to install packages with `sudo`.
- The concept notes [[Lynis]] and [[CIS-Benchmarks-Linux]].
- Completion of [[Linux-Hardening-Lab]] is helpful.

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `lynis-vm`.
- Lynis from the distribution repository or the official source, installed only inside the VM.
- A text viewer such as `less` or `grep`.
- Hypervisor snapshot support.

## Lab Environment

You work inside one Linux VM. The audit reads local configuration and does not exploit anything. Take the `lynis-clean` snapshot before you begin. All output stays inside the VM.

The diagram shows the audit workflow.

```mermaid
flowchart TD
    A["Run Lynis locally"] --> B["Collect system configuration"]
    B --> C["Run individual tests"]
    C --> D["Report warnings and suggestions"]
    D --> E["Choose one low-risk fix"]
    E --> F["Apply and verify the fix"]
    F --> G["Re-run and compare the result"]
```

The loop is deliberate: audit, change one thing, and measure again.

## Initial Configuration

Install Lynis and confirm the version.

```bash
# Purpose: install Lynis from the distribution repository.
sudo apt update
sudo apt install -y lynis

# Purpose: confirm the installed version and help options.
lynis --version
lynis show help | head -20
```

`apt` installs the tool. `lynis --version` prints the version, and `lynis show help` lists the available commands. These need `sudo` only for installation.

If the repository version is old, note that fact rather than replacing packages from an unverified source. If `lynis` is not found, check the repository configuration.

## Safety Requirements

> [!warning]+ Read-only audit with one approved fix
>
> Run Lynis only inside `lynis-vm`. Do not apply its suggestions automatically and do not run any command the tool suggests without understanding it. Do not perform a remote or network scan. Take the `lynis-clean` snapshot before the audit and before the fix. Do not copy the report outside the VM if it contains host-specific details.

- Choose one low-risk fix that you can verify, such as a file permission or a sysctl value.
- Do not change package sources or remove packages on a suggestion alone.
- Restore the snapshot if the VM becomes unstable.
- Treat the report as guidance, not as a command list.

## Step-by-Step Procedure

1. Install Lynis and confirm the version as shown above.
2. Run a full local audit with `sudo lynis audit system` and save the output.
3. Read the report sections for warnings, suggestions, and the hardening index.
4. List the tests that produced warnings and explain one of them.
5. Choose one low-risk suggestion and apply it inside the VM.
6. Verify the change with a direct command before re-running the audit.
7. Re-run Lynis and compare the hardening index and warning count.
8. Explain why the index changed or stayed the same.
9. Delete the reports and restore the snapshot.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `lynis --version` | Show the installed version | None | User | A version string such as 3.x |
| `sudo lynis audit system` | Run a full local system audit | `audit system` selects the system audit | root for full results | Progress lines followed by a report |
| `sudo lynis audit system --quick` | Run a faster subset | `--quick` shortens the run | root | A shorter report |
| `sudo lynis audit system --logfile FILE` | Write the audit to a file | `--logfile` selects a path | root | Progress plus a written file |
| `grep -E 'Warning|Suggestion' FILE` | Extract findings from a report | `-E` extended regex | User | Lines containing warnings and suggestions |
| `grep 'Hardening index' FILE` | Find the hardening index | None | User | A line with a numeric score |

A small script runs the audit and extracts the key sections. Save it as `~/lynis-run.sh`.

```bash
#!/bin/bash
# Purpose: run a local Lynis audit and print the key findings.
# Authorized lab use only, inside lynis-vm.
set -euo pipefail
report="$HOME/lynis-report.txt"
sudo lynis audit system > "$report" 2>&1
echo "Hardening index:"
grep 'Hardening index' "$report" || echo "  not found"
echo "Warnings:"
grep -i 'warning' "$report" | head -20 || echo "  none"
echo "Report saved to $report"
```

Run it with `bash ~/lynis-run.sh`. The report can be long, so grep keeps the output focused.

## Expected Output

Illustrative report excerpt:

```text
[+] Hardening index: 68 [###################........]
Warnings (3):
  - No password set for single user mode
  - SSH option PermitRootLogin is set to yes
  - /etc/shadow has unsafe permissions
Suggestions:
  - Install a package audit tool
  - Check PAM configuration for password complexity
```

Illustrative hardening index after a fix:

```text
[+] Hardening index: 71 [####################........]
```

Version numbers, scores, and findings are illustrative. Your VM will produce its own findings depending on the installed packages and configuration. Do not treat these sample findings as facts about your system.

## Technical Explanation

Lynis runs a set of independent tests against the local system. Each test inspects a configuration file, a process, a permission, or a package and returns a status plus advice. The tool groups results into warnings, suggestions, and informational findings. Warnings are issues it considers important, suggestions are improvements, and the hardening index is a score derived from the passing tests.

The audit is read-only. It does not change the system and does not scan other hosts. This makes it safe to run in a lab and useful as a baseline. The report also lists the tests it performed, which helps you understand what was checked.

Running the tool with root privileges gives it access to files such as `/etc/shadow` permissions and kernel parameters. A user-level run produces a smaller report because some tests cannot read privileged files. The `--quick` option skips slower tests, which is useful for iteration but less complete.

The hardening index is a comparative measure, not a security guarantee. It can improve because a package was installed even if the practical risk did not change. Reading the individual findings is more valuable than chasing the number.

## Security Analysis

Automated auditing provides a broad, repeatable baseline. It finds common mistakes such as world-readable configuration files, permissive SSH settings, and missing updates. Re-running it after changes shows progress and helps track drift over time.

The main risk is treating the report as authoritative. A tool cannot understand your threat model, so some suggestions will not apply, and some real risks will not be covered. Blindly applying suggestions can break services. A finding should be understood before it is fixed, and an exception should be documented.

Detection uses repeated audits. A hardening index that drops over time or a warning that reappears after a patch indicates drift. Combining Lynis with focused tests, such as the audit rules in [[Audit-Rules-Lab]] and file integrity in [[File-Integrity-Lab]], gives both breadth and depth.

Mitigation is to review findings, apply changes one at a time, and keep a record of exceptions. Limitations include reliance on the tool's test database, the possibility of false positives, and the fact that a passing test does not prove the system is secure. Manual review remains essential.

## Verification

- `lynis --version` returns a version number.
- The first audit report contains a hardening index and a warnings section.
- The chosen fix is verified with a direct command before the second audit.
- The second report shows a changed hardening index or a reduced warning count.
- The report was written to a file inside the VM and reviewed.
- The VM state besides the chosen fix is unchanged.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `lynis` command not found | Package not installed | Install with `sudo apt install lynis` |
| Very few tests run | Audit executed without root | Re-run with `sudo lynis audit system` |
| The report has no hardening index | Output was filtered or truncated | Re-run with `--logfile` and read the full file |
| The index did not change after a fix | The fix was not counted by that test | Verify the fix directly and accept that the score is only a guide |
| The VM slows during the audit | Slow test groups included | Use `--quick` for iteration and a full run at the end |
| A suggested command is unclear | Advice is generic | Research the option before applying it; skip if not understood |

## Cleanup

1. Delete the report file with `rm ~/lynis-report.txt`.
2. Delete the helper script with `rm ~/lynis-run.sh`.
3. Undo the fix you applied, or leave it if the snapshot will be restored.
4. Shut down `lynis-vm` and restore the `lynis-clean` snapshot.

## Review Questions

1. What does the hardening index measure, and what does it not prove?
2. Why should an audit run with root privileges?
3. How do warnings, suggestions, and informational findings differ?
4. Why should you apply only one fix at a time?
5. Name one limitation of an automated audit tool.

## References

- [Lynis project documentation — CISecurity](https://cisecurity.org/projects/lynis/), current. Accessed 2026-11-25.
- [Lynis GitHub repository and manual — CISecurity](https://github.com/CISecurity/Lynis), current. Accessed 2026-11-25.
- [CIS Benchmarks — Center for Internet Security](https://www.cisecurity.org/cis-benchmarks), current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5 — NIST](https://doi.org/10.6028/NIST.SP.800-53r5), 2020. Accessed 2026-11-25.
- [Ubuntu Server Documentation — Canonical](https://documentation.ubuntu.com/server/), current. Accessed 2026-11-25.
