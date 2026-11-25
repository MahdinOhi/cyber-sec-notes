---
title: SELinux Policy Lab
aliases:
  - SELinux Policy Lab
  - SELinux Type Enforcement Lab
tags:
  - operating-system-security
  - access-control
  - linux
  - selinux
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SELinux Policy Lab

> [!info]+ Key idea
>
> SELinux adds a mandatory access control layer that checks every access against a policy, even for root. This lab runs in a disposable VM and shows how to read contexts, decide an access with `sepolicy`, and write a small custom policy module that grants one narrow permission.

## Title and Objective

This lab is called SELinux Policy Lab. The objective is to understand how an SELinux policy decision is made and how to extend a policy safely. You will read file and process contexts, use `sesearch` and `sepolicy` to inspect the loaded rules, observe a denial in the audit log, and build a minimal policy module that allows exactly one access. All work is in an isolated Fedora or RHEL family virtual machine where SELinux is enforcing.

The theory behind this lab is in [[SELinux-Architecture]] and [[SELinux-Policy]]. Related practical work is in [[SELinux-Troubleshooting-Lab]].

## Difficulty

Advanced. You need comfort with the Linux command line and the ideas in [[Access-Control-Fundamentals]] and [[MAC]].

## Learning Outcomes

After you finish this lab you can:

1. Read SELinux contexts on files and processes.
2. Explain how type enforcement decides an access.
3. Use `sesearch` and `sepolicy` to query the loaded policy.
4. Read an AVC denial and identify the source type, target type, class, and permission.
5. Compile and load a minimal custom policy module that grants one access.

## Prerequisites

- A Fedora or RHEL 9 family virtual machine named `selinux-vm` with a snapshot named `selinux-clean`.
- SELinux in enforcing mode with the targeted policy.
- The `policycoreutils-devel`, `setools-console`, and `audit` packages installed.
- The concept notes [[SELinux-Architecture]] and [[SELinux-Policy]].

## Required Tools

- One Fedora or RHEL 9 family virtual machine, `selinux-vm`.
- SELinux utilities: `sestatus`, `getenforce`, `ls -Z`, `ps -eZ`, `sepolicy`, `sesearch`.
- Policy development tools: `checkmodule`, `semodule_package`, `semodule`.
- Snapshot support in the hypervisor.

## Lab Environment

You work in `~/selinux-lab` inside the VM. The exercise uses a simple test daemon or a labeled file in your home directory, and it never touches real service data. Confirm the VM is isolated and take the `selinux-clean` snapshot before you begin.

The diagram shows the decision path for one access under type enforcement.

```mermaid
flowchart TD
    A["Subject process with a source type"] --> B["Object with a target type"]
    B --> C["Policy lookup for source target and class"]
    C --> D["Allow rule found"]
    C --> E["No allow rule found"]
    D --> F["Access permitted"]
    E --> G["Access denied and AVC logged"]
```

The kernel performs this check after the ordinary discretionary check, so SELinux can deny an action that Unix permissions would allow.

## Initial Configuration

Confirm SELinux state and install the tools.

```bash
# Purpose: confirm SELinux mode and policy type.
sestatus
getenforce

# Purpose: install policy inspection and build tools.
sudo dnf install -y policycoreutils-devel setools-console audit

# Purpose: prepare an isolated workspace.
mkdir -p ~/selinux-lab
cd ~/selinux-lab
```

`sestatus` prints the SELinux status, policy name, and mode. `getenforce` prints Enforcing, Permissive, or Disabled. `dnf` installs the required packages on Fedora or RHEL family systems. These steps need `sudo` for installation only.

If SELinux is Disabled, enable it in the VM configuration and reboot before continuing. If `dnf` reports that a package is missing, check the repository configuration inside the VM.

## Safety Requirements

> [!warning]+ Mandatory policy experiment
>
> Work only inside `selinux-vm`. Write policy module sources only in `~/selinux-lab`. Do not edit the system policy source tree or load modules that grant broad rights such as `allow domain *:* *;`. Take the `selinux-clean` snapshot before loading any module. Remove your module during cleanup.

- Never set SELinux to Disabled as a workaround inside the exercise.
- Do not grant access to `unconfined_t` or to broad attribute groups in the custom module.
- Keep the module narrow to one source type, one target type, one class, and one permission.
- If the VM becomes unusable, restore the snapshot instead of forcing changes on the host.

## Step-by-Step Procedure

1. Confirm SELinux mode and install tools as shown above.
2. Inspect contexts with `ls -Z` on a test file and `ps -eZ` on a process.
3. Use `sepolicy info` and `sesearch` to list allow rules involving your shell type.
4. Create a test file with a restrictive type, such as `etc_t`, using `semanage fcontext` and `restorecon` in the lab area.
5. Try to read the file and observe whether the access is allowed or denied in enforcing mode.
6. If a denial occurs, read it with `ausearch -m AVC` and identify its four parts.
7. Write a minimal Type Enforcement module in `~/selinux-lab` that grants the single missing permission.
8. Compile it with `checkmodule`, package it with `semodule_package`, and load it with `semodule`.
9. Verify the new rule with `sesearch` and repeat the access test.
10. Remove the module with `semodule -r`, restore contexts, and restore the snapshot.

## Commands and Scripts

The policy module is written in the Type Enforcement language. Save this example as `~/selinux-lab/labread.te` and adapt the types to match the denial you observed.

```text
module labread 1.0;

require {
    type etc_t;
    type shell_t;
    class file { read getattr open };
}

allow shell_t etc_t:file { read getattr open };
```

The `require` block declares the types and classes used. The `allow` rule grants three file permissions from `shell_t` to `etc_t`. Replace `shell_t` with the actual source type from your AVC denial.

Compile, package, and load it with these commands.

```bash
# Purpose: build and load the narrow test policy module.
checkmodule -M -m -o labread.mod labread.te
semodule_package -o labread.pp -m labread.mod
sudo semodule -i labread.pp
sudo semodule -l | grep labread
```

`checkmodule -M` builds a non-MLS module and `-m` writes a module file. `semodule_package` turns it into a policy package. `semodule -i` installs it into the loaded policy. `semodule -l` lists installed modules.

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `sestatus` | Show SELinux status and mode | None | User | Status lines including Policy version and Mode |
| `getenforce` | Print only the current mode | None | User | `Enforcing`, `Permissive`, or `Disabled` |
| `ls -Z FILE` | Show the SELinux context of a file | `-Z` adds the context column | User | `unconfined_u:object_r:etc_t:s0` style output |
| `ps -eZ` | Show process contexts | `-e` all processes, `-Z` context | User | A list with contexts in the label column |
| `sepolicy info` | Summarise the loaded policy | None | User | Policy type, version, and class counts |
| `sesearch -A -s TYPE -t TYPE` | Find allow rules between types | `-A` allow rules, `-s` source, `-t` target | User | Matching allow rules or no output |
| `ausearch -m AVC -ts recent` | Read recent SELinux denials | `-m` message type, `-ts` time | `sudo` | AVC records with source, target, class, and permissions |
| `checkmodule -M -m -o OUT.te` | Compile a TE module | `-M` no MLS, `-m` module output | User | No output on success; parse errors on failure |
| `semodule_package -o OUT.pp -m MOD` | Package a module | `-o` output, `-m` module file | User | No output on success |
| `semodule -i PP` | Install a policy module | `-i` install | root | No output; `Invalid module` if the package is bad |
| `semodule -r NAME` | Remove a policy module | `-r` remove by name | root | No output |

A helper script can summarise the context of a path and the current mode. Save as `~/selinux-lab/context-summary.sh`.

```bash
#!/bin/bash
# Purpose: print SELinux mode and the context of a given path.
# Authorized lab use only, inside selinux-vm.
set -euo pipefail
echo "Mode: $(getenforce)"
echo "Context of $1:"
ls -Zd "$1"
```

Run it with `bash ~/selinux-lab/context-summary.sh ~/selinux-lab`. The `ls -Zd` option shows the context of the directory itself rather than its contents.

## Expected Output

Illustrative `sestatus` excerpt:

```text
SELinux status:                 enabled
SELinuxfs mount:                /sys/fs/selinux
Loaded policy name:             targeted
Current mode:                   enforcing
Policy version:                 34
```

Illustrative context of a file:

```text
unconfined_u:object_r:etc_t:s0 /home/labuser/selinux-lab/testfile
```

The four fields are user, role, type, and range. Type enforcement mainly uses the third field. Illustrative AVC denial:

```text
type=AVC msg=audit(1764028800.123:45): avc: denied { read } for
pid=2345 comm="cat" name="testfile" scontext=unconfined_u:unconfined_r:shell_t:s0
tcontext=unconfined_u:object_r:etc_t:s0 tclass=file permissive=0
```

The source context is `shell_t`, the target type is `etc_t`, the class is `file`, and the permission is `read`. Illustrative `sesearch` result after loading the module:

```text
allow shell_t etc_t:file { read getattr open };
```

Exact types, timestamps, and identifiers are illustrative. Your VM will produce its own values, so build the module from the denial you actually see.

## Technical Explanation

SELinux implements mandatory access control through type enforcement. Every process and object carries a context with four parts: user, role, type, and range. The type of a process is called a domain, and the policy contains allow rules that connect a source domain to a target type for a given object class and set of permissions. The kernel checks these rules after the normal Unix permission check has passed. If either layer denies, the access fails.

The check happens in the Linux Security Module framework. When a process calls an operation such as open, a hook in the kernel asks SELinux whether the access is allowed. SELinux looks up the source context, target context, class, and requested permission in a policy decision cache, then returns allow or deny. A denial produces an AVC message in the audit log.

Policy is compiled from source modules into a binary form and loaded into the kernel with `semodule`. The `require` statement in a module declares existing types and classes so the module can reference them. Writing a narrow rule that names one source, one target, one class, and a small permission set is the safest way to extend a policy.

The `sesearch` tool queries the loaded policy, and `sepolicy` provides helpers for common queries. These tools do not change policy; they only read it. This makes them safe for analysis before you write a module.

## Security Analysis

SELinux limits damage from a compromised process. Even if an attacker gains root in a confined domain, the policy can prevent reading password hashes or writing to system binaries. This is a stronger boundary than Unix permissions because the user cannot override it. The earlier labs on SUID and capabilities show that discretionary and privilege mechanisms can be bypassed by a bug; mandatory policy provides a second, independent check.

The AVC denial is the primary diagnostic signal. It records the source type, target type, class, permission, and process name. A security analyst uses these fields to decide whether the denial is an attack or a legitimate application that needs a new rule. The dangerous response is to switch to permissive mode globally or to add a broad allow rule, both of which remove protection.

Detection and alerting focus on denial volume and unusual denials. Many denials from one domain may indicate a misconfiguration or an attack. A denial involving a sensitive target type deserves immediate review. Audit rules and the audit log are covered in [[Audit-Rules-Lab]].

Mitigation is to write the narrowest rule, keep services confined, and use `audit2allow` only as a starting point that you then review by hand. A limitation is that a policy is only as good as its type coverage; unconfined domains bypass type enforcement for most operations, so an audit should list them.

## Verification

- `getenforce` returns Enforcing throughout the lab.
- `ls -Z` shows the four context fields on the test file.
- `ausearch -m AVC -ts recent` shows a denial with the four parts before the module is loaded.
- `semodule -l | grep labread` lists the module after loading.
- `sesearch -A -s shell_t -t etc_t` shows the new allow rule.
- The access test succeeds after the module is loaded and fails after `semodule -r labread`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `checkmodule` reports an undeclared type | The type is missing from the require block | Add the exact type name from the AVC to the require block |
| `semodule -i` reports invalid module | Package built from a wrong module file | Rebuild with `checkmodule` and `semodule_package` in order |
| No denial appears in the log | The access was allowed or auditd is not running | Confirm with `sudo systemctl status auditd` and recheck the context |
| Denials continue after loading the module | The rule does not match the real source or permission | Read the new AVC and correct the type or permission set |
| `sesearch` shows no rule | Module was loaded into a different policy store | Check with `semodule -l` and confirm the module name |
| The VM cannot boot after policy work | A module broke the base policy | Boot into the hypervisor and restore the `selinux-clean` snapshot |

## Cleanup

1. Remove the module with `sudo semodule -r labread`.
2. Verify with `semodule -l | grep labread` that it no longer appears.
3. Delete the source, module, and package files with `rm -f ~/selinux-lab/labread.*`.
4. Remove the helper script and the workspace with `rm -rf ~/selinux-lab`.
5. Confirm SELinux is still Enforcing with `getenforce`.
6. Shut down `selinux-vm` and restore the `selinux-clean` snapshot.

## Review Questions

1. What four parts make up an SELinux context?
2. Why does SELinux check access after the ordinary Unix permission check?
3. What four pieces of information do you read from an AVC denial to write a rule?
4. Why is a narrowly scoped allow rule safer than permissive mode?
5. What does the require block in a policy module do?

## References

- [SELinux Project Wiki — SELinux Project](https://github.com/SELinuxProject/selinux/wiki), current. Accessed 2026-11-25.
- [SELinux Policy Language — SELinux Project](https://github.com/SELinuxProject/selinux/blob/main/secilc/docs/README.md), current. Accessed 2026-11-25.
- [checkmodule(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/checkmodule.8.html), current. Accessed 2026-11-25.
- [semodule(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/semodule.8.html), current. Accessed 2026-11-25.
- [sesearch(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/sesearch.1.html), current. Accessed 2026-11-25.
- [Red Hat SELinux User Guide — Red Hat](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/), version 9. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, Access Control family — NIST](https://doi.org/10.6028/NIST.SP.800-53r5), 2020. Accessed 2026-11-25.
