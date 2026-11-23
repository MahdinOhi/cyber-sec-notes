---
title: "Verify Installed Patch Versions"
aliases:
  - Patch Verification Lab
  - Installed Version Confirmation
tags:
  - system-security
  - patch-management
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Verify Installed Patch Versions

> [!info]+ Key idea
>
> An update is not finished until you can prove the new version is installed and active. This lab checks patch state from several angles: the package database, the repository view, the running kernel, and the services still holding old code in memory.

> [!warning]+ Authorisation boundary
>
> Work only on owned virtual machines on an internal or host-only network. Never scan public IP addresses and never modify a system without written authorisation. All addresses and credentials here are private lab values.

## Lab Title

Verify Installed Patch Versions — confirming that applied updates are installed, active, and complete on an owned Ubuntu 24.04 LTS VM.

## Objective

By the end of this lab you will be able to:

1. Read the exact installed version of a package from the dpkg database.
2. Cross-check it with APT's view using `apt-cache policy` and `apt list`.
3. Distinguish between an installed package version and code actually running in memory.
4. Check kernel and boot state after a kernel update.
5. Confirm there are no remaining upgradable packages.
6. Record version evidence in a table suitable for a compliance report.

This lab completes the verification step described in [[Patch-Verification]] and supports [[Patch-Compliance]] and [[Security-Baseline-Validation]].

## Difficulty Level

Beginner to intermediate. Commands are read-only. The challenge is understanding what each source of truth actually proves.

## Required Knowledge

Review these notes first:

- [[Patch-Verification]] — why verification is a separate lifecycle stage.
- [[Patch-Compliance]] — how version evidence becomes a compliance record.
- [[Kernel-Updates]] — why a reboot is part of a kernel patch.
- [[Configuration-Drift]] — how systems fall back to old states.

## Required Tools

- An owned Ubuntu 24.04 LTS VM on a host-only or internal network.
- The patched state from [[Apply-Updates-in-Test-Environment]], or a VM where you reapplied the updates.
- `dpkg`, `dpkg-query`, `apt`, `apt-cache`, `uname`, `systemctl`, and optionally `needrestart` and `debsums`.
- Dummy account `labuser` / `P@ssw0rd-Lab-Only`.

## Lab Environment

| Role | Hostname | Address | Operating system |
|---|---|---|---|
| Target VM | `lab-pkg` | `192.168.56.22` | Ubuntu 24.04 LTS |
| Network | — | `192.168.56.0/24` | Host-only, no bridge |

## Network and System Architecture

```mermaid
flowchart TD
    subgraph ONDISK["On disk"]
        DB["dpkg database (dpkg -s, dpkg-query)"]
        FILES["Package files (debsums)"]
    end
    subgraph INMEM["In memory"]
        PROC["Running processes (needrestart)"]
        KERN["Running kernel (uname -r)"]
    end
    REPO["Repository view (apt-cache policy)"] --> CMP["Compare installed vs candidate"]
    DB --> CMP
    FILES --> CMP
    PROC --> ACT["Is the new code active?"]
    KERN --> ACT
    CMP --> REPORT["Verification table"]
    ACT --> REPORT
```

Two questions are being answered. "What version is installed?" comes from the package database and files. "Is that version active?" comes from the running kernel and processes. A host can pass the first and fail the second, which is the trap this lab is designed to expose.

## Safety Requirements

> [!warning]+ Isolate and snapshot first
>
> Use an isolated VM on a host-only or internal network. Take a snapshot before any configuration change. Do not use production systems.

Specific rules for this lab:

- Never scan public IP addresses or unauthorised systems.
- All commands here are read-only; do not upgrade or reboot unless a step explicitly asks you to.
- If `debsums` reports changed files, investigate before treating a host as compliant; changed files may be legitimate local configuration or a sign of tampering.
- Use only the dummy credentials above.

## Initial System State

The VM has the updates applied in the previous lab. `openssh-server`, `libc6`, and `nginx` should now be at their Candidate versions. The snapshot `before-patch-test` still exists for comparison. A kernel update may also have been installed but not yet activated by a reboot.

## Step-by-Step Procedure

1. Read installed versions from the dpkg database for the three target packages.
2. Cross-check with APT's installed and candidate view.
3. Confirm no upgradable packages remain.
4. Check the running kernel against the newest installed kernel package.
5. Check for services still using replaced libraries.
6. Verify package file integrity with `debsums` if available.
7. Build a verification table with expected and actual versions.
8. Decide whether the host is verified, partially verified, or needs reboot.

## Commands and Scripts

Exact installed version from dpkg. Both forms read `/var/lib/dpkg/status`:

```bash
dpkg -s openssh-server libc6 nginx | grep -E '^(Package|Status|Version):'
dpkg-query -W -f='${binary:Package}\t${Version}\n' openssh-server libc6 nginx
```

Cross-check with APT. The Installed line should match dpkg; the Candidate line should now be the same if the update was applied:

```bash
apt-cache policy openssh-server libc6 nginx
```

Confirm nothing remains. A short list or empty output is the goal:

```bash
apt list --upgradable 2>/dev/null | tail -n +2
apt-mark showhold
```

Check kernel state. `uname -r` shows the running kernel; `dpkg -l` shows installed kernel images:

```bash
uname -r
dpkg -l | grep -E '^ii\s+linux-image-[0-9]' | awk '{print $2, $3}'
```

If the newest installed image is not the one reported by `uname -r`, a reboot is required before the update is active.

Check services holding old libraries:

```bash
sudo needrestart -b 2>/dev/null || echo "needrestart not installed"
```

Check file integrity. `debsums` compares installed files against the package's recorded checksums; install it first if needed:

```bash
sudo debsums -c 2>/dev/null | head -n 20 || echo "debsums not installed"
```

A quiet result means no mismatch was found. Changed configuration files are normal; changed binaries deserve investigation.

## Expected Output

Illustrative output from Ubuntu 24.04 LTS:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ dpkg-query -W -f='${binary:Package}\t${Version}\n' openssh-server libc6 nginx
libc6           2.35-0ubuntu3.8
nginx           1.24.0-2ubuntu7.4
openssh-server  1:9.6p1-3ubuntu13.6

$ uname -r
6.8.0-45-generic

$ dpkg -l | grep -E '^ii\s+linux-image-[0-9]' | awk '{print $2, $3}'
linux-image-6.8.0-45-generic 6.8.0-45.45
linux-image-6.8.0-47-generic 6.8.0-47.47
```

Here the running kernel `6.8.0-45-generic` is older than an installed `6.8.0-47-generic`, so the kernel patch is installed but not active. That is a partially verified host until reboot.

Verification table for your lab note:

| Package | Expected version (Candidate) | Installed version | Active / checked | Result |
|---|---|---|---|---|
| `openssh-server` | `1:9.6p1-3ubuntu13.6` | `1:9.6p1-3ubuntu13.6` | Service active | Verified |
| `libc6` | `2.35-0ubuntu3.8` | `2.35-0ubuntu3.8` | needrestart clean | Verified |
| `nginx` | `1.24.0-2ubuntu7.4` | `1.24.0-2ubuntu7.4` | HTTP 200 on localhost | Verified |
| `linux-image` | `6.8.0-47.47` | `6.8.0-47.47` | Running `6.8.0-45` | Reboot required |

## Technical Explanation

The dpkg database is the authoritative record of which package version was unpacked and configured. `dpkg -s` shows the full record including Status; `dpkg-query -W -f` is better for scripts because you control the output format. APT reads the same database but adds repository knowledge, so `apt-cache policy` is the right tool for comparing Installed with Candidate.

That comparison is not the whole story. Linux loads a shared library into a process's address space when the process starts. Replacing the library on disk does not rewrite that memory. A process must be restarted to use the new code. Kernel updates are similar but more absolute: the running kernel image was loaded at boot, so only a reboot activates a new one. These facts are why verification includes `needrestart` and `uname -r`, not just `dpkg -s`.

`debsums` adds a third perspective: file integrity. It compares each installed file with a checksum recorded at package installation time. A mismatch may be harmless (you edited a config file) or serious (a binary was replaced). In a security context, unexplained mismatches are findings to investigate, because a patch can be silently undone. This connects to [[Security-Baseline-Validation]] and [[Configuration-Drift]].

An empty `apt list --upgradable` result is useful evidence but not sufficient on its own. It can be empty because a package is held, because the index is stale, or because the repository is misconfigured. Check `apt-mark showhold` and the source list before declaring success.

## Verification Procedure

1. For each of the three packages, confirm Installed equals Candidate in `apt-cache policy`.
2. Confirm `dpkg-query` and `dpkg -s` report the same version, proving two independent reads agree.
3. Confirm `apt list --upgradable` is empty or contains only documented holds.
4. Compare `uname -r` with the newest installed `linux-image` package and record whether a reboot is needed.
5. Run `needrestart` and either restart flagged services or document why not.
6. Save the verification table as the evidence artifact for this stage of the lifecycle.

## Common Errors

- Reporting a host as patched using only `apt list --upgradable`, without checking kernel or service state.
- Confusing the Candidate version with the Installed version in `apt-cache policy` output.
- Forgetting `sudo` on `needrestart` or `debsums`, which limits what they can inspect.
- Treating a changed configuration file reported by `debsums` as a compromised binary without investigation.
- Ignoring a held package that still appears in `apt-mark showhold`.

## Troubleshooting

If dpkg and APT disagree on the installed version, the package database may be inconsistent; run `sudo dpkg --audit` to inspect. If `debsums` reports many changed files, check whether the package uses conffiles that are expected to change. If `needrestart` is unavailable, you can list open files with `lsof` and look for deleted library paths, but that is less complete. If the running kernel remains old after a reboot, check the GRUB default entry and confirm the new image was generated correctly.

## Security Observations

Verification is where patch management becomes evidence rather than intention. A host that is patched on disk but running old code in memory is a real and common gap, especially for shared libraries and kernels. This is also where compliance and security diverge slightly: a compliance check may accept an installed version, while a security check asks whether the vulnerable code can still execute. Mature programmes record both. The verification table you built is the same shape of evidence used in [[Patch-Compliance]] reports and in the final assessment in the learning plan.

## Cleanup Procedure

This lab is read-only. Keep the verification table and command outputs for the patch inventory report lab. If you rebooted to activate a kernel, confirm the VM returns to the host-only adapter and that SSH is reachable again. Remove any temporary files you created with `rm` when they are no longer needed.

## Questions

1. Why is `dpkg -s` a better source for the installed version than `apt-cache policy` alone?
2. Give one reason a service might still run old code after its library was upgraded.
3. What does a mismatch between `uname -r` and the newest installed `linux-image` package mean?
4. How can `debsums` output be both useful and misleading?
5. Why can an empty `apt list --upgradable` result be a false assurance?

## References

- [dpkg-query manual page](https://man7.org/linux/man-pages/man1/dpkg-query.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [apt-cache manual page](https://manpages.debian.org/stable/apt/apt-cache.8.en.html) — Debian project, current stable. Accessed 2026-11-23.
- [needrestart project documentation](https://github.com/liske/needrestart) — needrestart project, current. Accessed 2026-11-23.
- [debsums manual page](https://manpages.debian.org/stable/debsums/debsums.1.en.html) — Debian project, current stable. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
