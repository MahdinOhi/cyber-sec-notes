---
title: SELinux Troubleshooting Lab
aliases:
  - SELinux Troubleshooting Lab
  - AVC Denial Analysis Lab
tags:
  - operating-system-security
  - linux-security
  - selinux
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SELinux Troubleshooting Lab

> [!info]+ Key idea
>
> An SELinux denial is a structured message, not a mysterious failure. This lab teaches a repeatable method: read the AVC record, find the context mismatch, decide whether the access is legitimate, and apply the smallest fix.

## Title and Objective

This lab is called SELinux Troubleshooting Lab. The objective is to diagnose an SELinux denial systematically in a disposable Fedora or RHEL family virtual machine. You will produce a denial in a controlled way, read it with `ausearch` and `sealert`, interpret every field, choose a fix, and verify that the service works again. You will not disable SELinux as a shortcut.

The theory behind this lab is in [[SELinux-Architecture]] and [[SELinux-Policy]]. It follows [[SELinux-Policy-Lab]].

## Difficulty

Advanced. You need the type enforcement concepts from [[SELinux-Policy-Lab]].

## Learning Outcomes

After you finish this lab you can:

1. Explain the fields of an SELinux AVC denial.
2. Use `ausearch` and `sealert` to read a denial.
3. Distinguish a wrong file context from a missing allow rule.
4. Apply a narrow fix with `semanage fcontext` and `restorecon` or a small policy module.
5. Verify the fix and document the decision.

## Prerequisites

- A Fedora or RHEL 9 family virtual machine named `selinux-ts-vm` with a snapshot named `selinux-ts-clean`.
- SELinux in enforcing mode with the targeted policy.
- The `setroubleshoot-server`, `policycoreutils-devel`, and `audit` packages installed.
- The concept notes [[SELinux-Architecture]] and [[SELinux-Policy]].

## Required Tools

- One Fedora or RHEL 9 family virtual machine, `selinux-ts-vm`.
- Tools: `ausearch`, `sealert`, `getenforce`, `ls -Z`, `semanage`, `restorecon`, `grep`, and `journalctl`.
- A test service that is already confined, such as a local HTTP server, used only inside the VM.
- Hypervisor snapshot support.

## Lab Environment

You work inside one Linux VM. You will create a denial by placing a test file with the wrong context in a location the confined service reads. The VM is isolated and needs no external network. Take the `selinux-ts-clean` snapshot before you begin.

The diagram shows the troubleshooting loop used in this lab.

```mermaid
flowchart TD
    A["Service fails or access is denied"] --> B["Read the AVC record"]
    B --> C["Identify source type, target type, class, permission"]
    C --> D["Is the target context correct"]
    D -->|"no"| E["Fix the context with semanage and restorecon"]
    D -->|"yes"| F["Is an allow rule missing"]
    F -->|"yes"| G["Write a narrow policy module"]
    E --> H["Verify and retest"]
    G --> H
```

The loop forces you to check context before concluding that the policy needs changing.

## Initial Configuration

Confirm SELinux mode and install the analysis tools.

```bash
# Purpose: confirm SELinux is enforcing.
getenforce
sestatus | grep -E 'Loaded policy name|Current mode'

# Purpose: install troubleshooting tools.
sudo dnf install -y setroubleshoot-server policycoreutils-devel audit

# Purpose: prepare a test directory.
mkdir -p ~/selinux-ts-lab
cd ~/selinux-ts-lab
```

`getenforce` prints the current mode, and `sestatus` prints the loaded policy. `dnf` installs the tools. These steps need `sudo` for installation only.

If the mode is Permissive, set it to Enforcing inside the VM with `sudo setenforce 1` and confirm. If a package is unavailable, check the repository configuration in the VM.

## Safety Requirements

> [!warning]+ No global disabling
>
> Do not run `setenforce 0` as a fix, do not set SELinux to Disabled, and do not add a broad allow rule. Work only inside `selinux-ts-vm`. Take the `selinux-ts-clean` snapshot before creating the denial or applying a fix. Remove test files and policy during cleanup.

- Keep SELinux in enforcing mode throughout.
- Apply the smallest fix that addresses the specific denial.
- Do not use `audit2allow` output without reading every line.
- If the VM fails to boot after a policy change, restore the snapshot.

## Step-by-Step Procedure

1. Confirm mode and install tools as shown above.
2. Choose a confined test service in the VM and record its process type with `ps -eZ`.
3. Create a test file in the service directory with a deliberately wrong context using `touch` and `chcon`.
4. Trigger the service to read the file and observe the failure.
5. Read the denial with `sudo ausearch -m AVC -ts recent` and record the four key fields.
6. Run `sudo sealert -a /var/log/audit/audit.log` and compare its advice with your own analysis.
7. Decide that the target context is wrong and fix it with `semanage fcontext` and `restorecon`.
8. Retest the service and confirm the denial stops.
9. For a second denial that is genuinely a missing rule, write a narrow module and load it.
10. Remove the module, delete test files, and restore the snapshot.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `getenforce` | Print the current SELinux mode | None | User | `Enforcing` |
| `ps -eZ | grep SERVICE` | Show the process type of a service | `-eZ` list with contexts | User | A line with the domain such as `httpd_t` |
| `ls -Z FILE` | Show a file's context | `-Z` context column | User | `unconfined_u:object_r:user_home_t:s0` |
| `sudo chcon -t user_home_t FILE` | Temporarily change a file type | `-t` sets the type | root or owner with policy permission | No output; verify with `ls -Z` |
| `sudo ausearch -m AVC -ts recent` | Read recent denials | `-m` type, `-ts` time range | root | AVC records with source, target, class, and permission |
| `sudo sealert -a /var/log/audit/audit.log` | Generate human-readable advice | `-a` analyse a file | root | Summaries and suggested fixes |
| `sudo semanage fcontext -a -t httpd_sys_content_t PATH` | Add a persistent context rule | `-a` add, `-t` type | root | No output |
| `sudo restorecon -v PATH` | Apply the correct context to a path | `-v` verbose | root | `Relabeled PATH from ... to ...` |
| `sudo setenforce 1` | Set enforcing mode | `1` enforcing, `0` permissive | root | No output |

A reusable analysis script prints only the fields you need. Save it as `~/selinux-ts-lab/avc-summary.sh`.

```bash
#!/bin/bash
# Purpose: print a compact view of the most recent SELinux denial.
# Authorized lab use only, inside selinux-ts-vm.
set -euo pipefail
echo "SELinux mode: $(getenforce)"
echo "Recent AVC records:"
sudo ausearch -m AVC -ts recent 2>/dev/null | grep -E 'avc:|type=AVC' | tail -5 || echo "  none found"
```

Run it with `bash ~/selinux-ts-lab/avc-summary.sh`. The grep keeps only the denial lines, and `tail -5` limits the output to the latest entries.

## Expected Output

Illustrative AVC denial:

```text
type=AVC msg=audit(1764030000.100:88): avc: denied { open } for pid=4102 comm="httpd"
path="/var/www/html/labtest.txt" scontext=system_u:system_r:httpd_t:s0
tcontext=unconfined_u:object_r:user_home_t:s0 tclass=file permissive=0
```

The source type is `httpd_t`, the target type is `user_home_t`, the class is `file`, and the permission is `open`. Illustrative `sealert` summary:

```text
SELinux is preventing httpd from open access on the file labtest.txt.
If you want httpd to read this file, the file context should be httpd_sys_content_t.
```

Illustrative `restorecon` output:

```text
Relabeled /var/www/html/labtest.txt from unconfined_u:object_r:user_home_t:s0 to unconfined_u:object_r:httpd_sys_content_t:s0
```

Types and identifiers are illustrative. Your VM will produce its own values based on the service and file you choose.

## Technical Explanation

An AVC denial records a decision made by SELinux. The source context identifies the process domain, the target context identifies the object, the class names the kind of object such as file or socket, and the permission names the operation such as open or write. Reading these four fields is enough to understand most denials.

There are two common causes. The first is a wrong target context. A service may be allowed to read files of type `httpd_sys_content_t`, but a file created by a user has type `user_home_t`. The fix is to set a persistent context rule with `semanage fcontext` and then relabel with `restorecon`. A context changed with `chcon` alone is temporary and can be lost on a relabel.

The second cause is a genuine missing allow rule. This happens when a service performs a new but legitimate operation that the policy does not describe. The fix is a narrow policy module that grants exactly that permission between those types. Adding a broad rule or switching to permissive mode removes the control entirely.

`ausearch` queries the audit log for AVC records. `sealert` from setroubleshoot reads the same records and suggests likely fixes based on a plugin database. The suggestions are helpful but must be reviewed; accepting them blindly can grant too much access.

## Security Analysis

Troubleshooting SELinux is a security decision, not just an operational task. Every denial asks whether the access should be allowed. A diligent analyst checks the context first, because a wrong label is a common and low-risk fix. Only when the context is correct should a policy change be considered.

The danger is the shortcut. Setting permissive mode makes every denial a log entry with no enforcement, so the system appears to work while the protection is gone. A broad allow rule has a similar effect. Both are unacceptable on a production system and are forbidden in this lab for that reason.

Detection uses the denial records themselves. A service that suddenly produces new denials may have been updated, misconfigured, or compromised. A target type that is unusual for the service, such as a home directory type for a web server, is a strong signal. Central logging and regular review make these patterns visible.

Mitigation is to document each approved fix, use persistent context rules, and keep custom modules small and reviewed. A limitation is that SELinux denials can be noisy during development, which encourages shortcuts. Maintaining a separate development policy or a controlled permissive domain for the test service is safer than weakening the whole system.

## Verification

- `getenforce` remains `Enforcing` throughout the lab.
- `ausearch -m AVC` shows a denial with all four key fields.
- `ls -Z` on the test file shows the context before and after the fix.
- After `restorecon`, the file has the expected type such as `httpd_sys_content_t`.
- The service reads the file successfully and no new denial appears.
- The custom module, if used, is listed by `semodule -l` and removed during cleanup.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No AVC records appear | Audit daemon not running or time filter too narrow | Check `sudo systemctl status auditd` and use `-ts today` |
| `sealert` suggests a broad rule | Plugin could not find a precise match | Read the AVC yourself and write a narrow rule |
| `restorecon` does not change the context | No persistent `fcontext` rule matches the path | Add the rule with `semanage fcontext -a` first |
| `semanage` reports command not found | Tool not installed | Install `policycoreutils-devel` and `semanage` package |
| The denial returns after a relabel | A `chcon` change was used instead of a persistent rule | Use `semanage fcontext` and `restorecon` |
| The VM fails to boot after loading a module | Module broke the policy | Restore the `selinux-ts-clean` snapshot |

## Cleanup

1. Remove any custom module with `sudo semodule -r NAME` and confirm with `semodule -l`.
2. Delete the persistent context rule you added with `sudo semanage fcontext -d PATH`.
3. Delete test files with `rm -f` using exact names.
4. Delete the analysis script with `rm ~/selinux-ts-lab/avc-summary.sh` and remove the directory.
5. Confirm SELinux is still Enforcing with `getenforce`.
6. Shut down `selinux-ts-vm` and restore the `selinux-ts-clean` snapshot.

## Review Questions

1. What four fields do you read from an AVC denial first?
2. Why should you check the file context before writing a policy rule?
3. Why is `chcon` not a permanent fix?
4. What is dangerous about setting permissive mode to solve a denial?
5. How does `sealert` help, and why must its advice be reviewed?

## References

- [SELinux Project Wiki — SELinux Project](https://github.com/SELinuxProject/selinux/wiki), current. Accessed 2026-11-25.
- [ausearch(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/ausearch.8.html), current. Accessed 2026-11-25.
- [restorecon(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/restorecon.8.html), current. Accessed 2026-11-25.
- [semanage(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/semanage.8.html), current. Accessed 2026-11-25.
- [Red Hat SELinux Troubleshooting guide — Red Hat](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/troubleshooting-problems-related-to-selinux), version 9. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5 — NIST](https://doi.org/10.6028/NIST.SP.800-53r5), 2020. Accessed 2026-11-25.
