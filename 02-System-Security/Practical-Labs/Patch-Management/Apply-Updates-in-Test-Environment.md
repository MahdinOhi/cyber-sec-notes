---
title: "Apply Updates in a Test Environment"
aliases:
  - Safe Patch Application Lab
  - Test Upgrade with Rollback
tags:
  - system-security
  - patch-management
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Apply Updates in a Test Environment

> [!info]+ Key idea
>
> Patching is a change, and every change needs a test and a way back. This lab applies the updates you identified on a snapshot-protected VM, watches for service and dependency effects, and proves that rollback works before you ever touch a real system.

> [!warning]+ Authorisation boundary
>
> Work only on owned virtual machines on an internal or host-only network. Never scan public IP addresses and never modify a system without written authorisation. All addresses and credentials here are private lab values.

## Lab Title

Apply Updates in a Test Environment — performing a controlled, reversible APT upgrade on an owned Ubuntu 24.04 LTS VM.

## Objective

By the end of this lab you will be able to:

1. Explain why testing patches in a disposable VM comes before deployment.
2. Take and verify a snapshot that makes rollback realistic.
3. Use a dry run to review exactly what APT will change.
4. Apply a single targeted upgrade and then a full upgrade, observing the difference.
5. Detect services that need a restart after library updates.
6. Roll back using the snapshot and confirm the original state.

This lab implements [[Patch-Testing]] and [[Patch-Deployment]], with rollback from [[Patch-Rollback]]. It follows directly from [[Identify-Outdated-Packages]].

## Difficulty Level

Intermediate. You will change system state. Careful reading of the dry-run output matters more than typing speed.

## Required Knowledge

Review these notes first:

- [[Patch-Testing]] — why a test group exists and what to observe.
- [[Patch-Deployment]] — staged rollout and change windows.
- [[Patch-Rollback]] — restore criteria and restore points.
- [[Patch-Identification]] — how you chose these updates.

## Required Tools

- An owned Ubuntu 24.04 LTS VM on a host-only or internal network.
- Hypervisor snapshot capability (VirtualBox, VMware, or similar).
- `apt`, `apt-get`, `dpkg`, `needrestart` (optional), and access to a console.
- The findings table from the previous lab.
- Dummy account `labuser` / `P@ssw0rd-Lab-Only`.

## Lab Environment

| Role | Hostname | Address | Operating system |
|---|---|---|---|
| Target VM | `lab-pkg` | `192.168.56.22` | Ubuntu 24.04 LTS |
| Network | — | `192.168.56.0/24` | Host-only; temporary NAT only for downloads |

## Network and System Architecture

```mermaid
flowchart LR
    SNAP[("Snapshot: before-patch-test")] --> DRY["Dry run: apt-get -s upgrade"]
    DRY --> DECIDE{"Plan acceptable?"}
    DECIDE -->|"No"| SNAP
    DECIDE -->|"Yes"| APPLY["apt-get upgrade / install --only-upgrade"]
    APPLY --> CHECK["Verify versions and service state"]
    CHECK --> RESULT{"Healthy?"}
    RESULT -->|"No"| ROLL["Restore snapshot"]
    RESULT -->|"Yes"| KEEP["Record as tested baseline"]
```

The snapshot is the safety net that makes the whole loop reversible. The dry run is the decision point: if it proposes removing packages or changing something unexpected, you stop and restore rather than apply. This is the practical form of a change gate.

## Safety Requirements

> [!warning]+ Isolate and snapshot first
>
> Use an isolated VM on a host-only or internal network. Take a snapshot before every configuration change. Do not use production systems.

Specific rules for this lab:

- Never scan public IP addresses or unauthorised systems.
- Never run these commands on a real host. This lab exists because updates can interrupt services.
- Take and verify a snapshot immediately before applying anything. Confirm you can restore it.
- Keep the VM console open. A package update can restart services or briefly drop network access.
- Do not use `apt-get dist-upgrade` with automatic yes on an unfamiliar system; read its plan first.
- Use only the dummy credentials above.

## Initial System State

The VM is the same `lab-pkg` from the previous two labs. `apt update` has been run, and the findings table shows an outdated `openssh-server`, `libc6`, and `nginx`. The snapshot `before-patch-test` has just been taken and verified. SSH is running and you can log in as `labuser`.

## Step-by-Step Procedure

1. Confirm the snapshot exists and note its name.
2. Re-run the simulation and save the full plan to a file.
3. Read the plan for removals and unusual package count.
4. Apply one targeted security upgrade using `apt-get install --only-upgrade`.
5. Verify that the target package version changed and the service is healthy.
6. Apply the remaining routine upgrades with `apt-get upgrade`.
7. Check for services that still run old libraries and restart them deliberately.
8. Test the application or service with a simple request.
9. Restore the snapshot and verify the original versions returned.

## Commands and Scripts

Confirm the snapshot from the VM's hypervisor. This command only documents the state inside the guest:

```bash
dpkg -s openssh-server | grep '^Version' | tee ~/pre-patch-version.txt
```

Save the full simulation plan:

```bash
sudo apt-get -s upgrade | tee ~/upgrade-plan.txt
grep -E '^(Inst|Remv) ' ~/upgrade-plan.txt
```

`Remv` lines mean packages would be removed. Any removal is a reason to stop and investigate.

Apply one targeted upgrade. `--only-upgrade` prevents installing a new package if the name does not exist, which is a safety guard:

```bash
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y --only-upgrade openssh-server
```

`DEBIAN_FRONTEND=noninteractive` stops packages from opening interactive prompts that would hang an automated session. In a lab you may omit it to see prompts, but you must then answer them. `-y` assumes yes to APT's confirmation question; use it only after reading the dry run.

Apply the remaining upgrades:

```bash
sudo DEBIAN_FRONTEND=noninteractive apt-get upgrade -y
```

Check for services needing restart. `needrestart` is optional and may need installation from the repository:

```bash
sudo needrestart -b 2>/dev/null || echo "needrestart not installed"
```

Restart a service deliberately and check status:

```bash
sudo systemctl restart ssh
systemctl is-active ssh
curl -I http://127.0.0.1 2>/dev/null | head -n 5
```

`curl -I` requests only HTTP headers from the local web server, proving it answers after the update.

## Expected Output

Illustrative output from Ubuntu 24.04 LTS:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ sudo apt-get install -y --only-upgrade openssh-server
Reading package lists... Done
Building dependency tree... Done
The following packages will be upgraded:
  openssh-server
1 upgraded, 0 newly installed, 0 to remove and 2 not upgraded.
Setting up openssh-server (1:9.6p1-3ubuntu13.6) ...

$ dpkg -s openssh-server | grep '^Version'
Version: 1:9.6p1-3ubuntu13.6

$ systemctl is-active ssh
active
```

The key signals are `0 to remove` and an active service afterwards. A message such as `The following packages will be REMOVED` means stop.

## Technical Explanation

APT installs packages in stages: it unpacks files, runs maintainer scripts, and configures the package. A maintainer script can stop a service, migrate a configuration file, or prompt the administrator. This is why an update that looks small on paper can interrupt a service. Testing on a disposable VM reveals those side effects without real-world cost.

`apt-get upgrade` upgrades installed packages but will not install new ones or remove installed ones to satisfy dependencies. `apt-get full-upgrade` may remove packages to resolve conflicts and is riskier. In a lab you can compare the two dry runs with `-s` before deciding. The discipline of choosing the least disruptive option is part of [[Patch-Deployment]].

Service restarts are a subtle part of patching. When a shared library such as `libc6` is replaced, running processes keep using the old copy in memory until they restart. A server can therefore appear patched on disk while still running vulnerable code. Tools such as `needrestart` identify these processes. Kernel updates are a special case: a reboot is required before the new kernel runs, which is why [[Kernel-Updates]] deserves separate planning.

Rollback in this lab is a VM snapshot, which restores disk state exactly. On a real system you would use package downgrades from the repository, a configuration backup, or a rebuild from a known-good image. The snapshot here models the restore point concept in [[Patch-Rollback]] and [[Emergency-Patching]].

## Verification Procedure

1. After the targeted upgrade, confirm `dpkg -s openssh-server | grep '^Version'` matches the Candidate version from the previous lab.
2. Confirm `systemctl is-active ssh` returns `active` and you can open a new SSH session.
3. After the full upgrade, re-run `apt list --upgradable` and confirm the list is empty or only contains held packages.
4. Check `needrestart` output and restart any flagged service deliberately, then retest with `curl -I`.
5. After restoring the snapshot, confirm the original version string from `~/pre-patch-version.txt` is back and that SSH still works.

## Common Errors

- Applying updates before confirming a restorable snapshot exists.
- Using `apt-get upgrade -y` without reading the dry run, accepting an unexpected removal.
- Assuming a patched library is active without checking whether services were restarted.
- Losing network access mid-update because a network service restarted; the console avoids panic.
- Forgetting a kernel update requires a reboot, not just a package version change.

## Troubleshooting

If an update hangs on an interactive prompt, open the console and answer it, then avoid `DEBIAN_FRONTEND=noninteractive` until you understand which package prompted. If SSH stops after the upgrade, use the console to check `systemctl status ssh --no-pager` and read the configuration diff; a package may have replaced a custom file. If `apt` reports broken dependencies, run `sudo apt --fix-broken install -s` first to see the proposed repair. If rollback is needed, shut down the VM before restoring the snapshot to avoid disk-state corruption.

## Security Observations

Speed without testing creates outages; delay without justification creates breaches. This lab shows how a test VM turns patching from a leap of faith into a measured change. Notice that the security fix and the routine fixes were handled differently: the security update was applied first and verified in isolation, which is the essence of [[Emergency-Patching]] when exposure is high. Record what you observed, because the patch inventory report later in this category should describe not only what was installed but also what was tested and how rollback was proven.

## Cleanup Procedure

1. Restore the `before-patch-test` snapshot with the VM shut down.
2. Start the VM and confirm original versions with `dpkg -s`.
3. Remove `~/upgrade-plan.txt` and `~/pre-patch-version.txt` if you no longer need the evidence, or keep them for the report lab.
4. If you installed `needrestart`, decide whether to keep it in the lab image; remove it with `sudo apt purge needrestart` if not.
5. Confirm network isolation is unchanged.

## Questions

1. Why is a snapshot more reliable than a written note for rollback?
2. What does a `Remv` line in the dry-run output tell you, and what should you do?
3. Why can a service still run old code after its library package was upgraded?
4. When would you choose `apt-get full-upgrade` over `apt-get upgrade`?
5. How did this lab demonstrate the difference between testing and deployment?

## References

- [apt-get manual page](https://manpages.debian.org/stable/apt/apt-get.8.en.html) — Debian project, current stable. Accessed 2026-11-23.
- [Ubuntu Server Documentation: Package management](https://documentation.ubuntu.com/server/how-to/software/package-management/) — Canonical, current. Accessed 2026-11-23.
- [needrestart project documentation](https://github.com/liske/needrestart) — needrestart project, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
