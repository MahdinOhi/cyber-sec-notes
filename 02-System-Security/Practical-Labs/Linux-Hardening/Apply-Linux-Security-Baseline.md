---
title: Apply Linux Security Baseline
aliases:
  - Linux Hardening Baseline Lab
  - CIS Benchmark Validation
  - System Hardening Checklist Lab
tags:
  - system-security
  - linux-hardening
  - baseline
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Apply Linux Security Baseline

> [!info]+ Key idea
>
> A security baseline is a documented minimum set of settings every host must meet. This lab combines the earlier hardening checks into one repeatable assessment, applies a small set of changes, and produces evidence that can be compared on future runs.

## Lab Title

Apply and Verify a Linux Security Baseline on an Isolated Ubuntu Virtual Machine.

## Objective

By the end of this lab you will be able to describe what a security baseline is and why baselines are derived from standards such as the CIS Benchmarks, build a small Bash script that checks representative hardening settings, run it to produce an evidence report, apply a limited set of baseline corrections, verify each correction with a command, and restore the VM afterwards. This lab consolidates the skills from the previous eight Linux hardening labs.

## Difficulty Level

Advanced. You will write and run a multi-check script and make several related changes, so you must understand the earlier labs and follow the rollback plan carefully.

## Required Knowledge

A baseline (also called a secure configuration baseline) is a defined set of settings considered the minimum acceptable security state for a system. The CIS Benchmarks are consensus documents that recommend such settings for many products. Configuration drift is the gradual divergence of a system from its baseline over time. A control is a specific safeguard, such as requiring key-only SSH login. Read [[Secure-System-Baselines]], [[CIS-Benchmarks]], and [[Hardening-Methodology]] before this lab, and revisit [[Security-Baseline-Validation]] and [[Configuration-Drift]] for how results are interpreted.

## Required Tools

- VirtualBox or VMware Workstation Player.
- An Ubuntu 24.04 LTS VM on a host-only network with a snapshot named `pre-baseline`.
- A terminal with `bash`, `sudo`, `awk`, `grep`, `stat`, `systemctl`, `sshd`, `ufw`, and `auditctl`.
- A text editor such as nano or VS Code.
- Dummy account `labuser` with password `Lab-Only-Password-123`.

## Lab Environment

Use one isolated Ubuntu VM on `192.168.56.0/24`. This lab reuses techniques from previous labs but packages them as a single assessment. Take the snapshot before any change. All values are dummy. Do not run the baseline script against a real system; it is designed for teaching, not as a compliance scanner.

## Network and System Architecture

The diagram shows the baseline workflow as a cycle: inspect, compare, correct, verify, and record. The VM is isolated, and the report is saved locally for later comparison.

```mermaid
flowchart TD
    SNAP["Snapshot: pre-baseline"]
    SCRIPT["Bash baseline script checks settings"]
    REPORT["Evidence report in home directory"]
    COMPARE["Compare with expected baseline"]
    FIX["Apply limited corrections"]
    VERIFY["Verify each correction"]
    DRIFT["Future runs detect configuration drift"]
    SNAP --> SCRIPT
    SCRIPT --> REPORT
    REPORT --> COMPARE
    COMPARE --> FIX
    FIX --> VERIFY
    VERIFY --> DRIFT
```

The loop back to drift detection shows the real value of a baseline: it is not a one-time task but a repeatable measurement.

## Safety Requirements

This lab makes several changes, including firewall and SSH-related checks. Keep an existing session and the hypervisor console open, validate SSH configuration with `sshd -t` before restarting, and add a firewall allow rule before enabling anything. Work only inside the isolated VM. The corrections are limited and reversible, and the snapshot is your guaranteed rollback. Never apply a baseline automatically to production without testing, because a wrong setting can interrupt access or services.

## Initial System State

Start from the snapshot-ready VM. Confirm the tools exist and create a working directory:

```bash
mkdir -p ~/baseline-lab
cd ~/baseline-lab
sudo auditctl -s >/dev/null 2>&1 || echo 'auditd not yet configured'
systemctl is-active ssh
```

`mkdir -p` creates the working directory without failing if it exists, and `cd` enters it. The following checks report the starting state of auditd and SSH. Verification: you should be in `~/baseline-lab` and SSH should be active.

## Step-by-Step Procedure

1. Write a Bash script that checks five representative controls and prints a labelled result for each.
2. Run the script and save its output as a baseline report.
3. Read the report and decide which findings need correction.
4. Apply a small set of safe corrections one at a time.
5. Re-run the script and confirm the findings changed as intended.
6. Manually verify each corrected control with a dedicated command.
7. Manually verify that management access still works.
8. Record both reports and note the differences.
9. Restore the VM to its original state.

## Commands and Scripts

Create the baseline script with the `write tool` equivalent in the shell using a heredoc:

```bash
cat > ~/baseline-lab/baseline-check.sh << 'EOF'
#!/usr/bin/env bash
# Baseline evidence gatherer for an Ubuntu lab VM.
echo "--- Linux baseline check: $(date -u +%FT%TZ) ---"
echo
echo "[1] UID 0 accounts (expect only root)"
awk -F: '($3 == 0) {print $1}' /etc/passwd
echo
echo "[2] World-writable files in /home (expect none or explained)"
find /home -xdev -perm -o=w -type f 2>/dev/null | head -20
echo
echo "[3] SSH effective settings"
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication' || echo 'sshd unavailable'
echo
echo "[4] Firewall status"
sudo ufw status verbose | head -8 || echo 'ufw unavailable'
echo
echo "[5] Critical file modes"
sudo stat -c '%a %U %n' /etc/passwd /etc/shadow 2>/dev/null
echo
echo "--- end of report ---"
EOF
chmod +x ~/baseline-lab/baseline-check.sh
```

Purpose: the script gathers five pieces of evidence: privileged accounts, world-writable files, key SSH settings, firewall state, and sensitive file modes. `chmod +x` makes it executable. `-xdev` keeps `find` on one filesystem, and `head` limits output. No destructive action is performed, so no extra privilege beyond the `sudo` calls inside is needed.

```bash
# Purpose: run the script and save the first report.
~/baseline-lab/baseline-check.sh | tee ~/baseline-lab/report-before.txt
```

`tee` shows output on screen and writes it to a file at the same time. This is your "before" evidence. Review it and list the findings in your notes.

```bash
# Purpose: apply a limited set of safe baseline corrections.
sudo chmod 640 /etc/shadow
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.1 to any port 22 proto tcp
sudo ufw --force enable
```

These corrections tighten a sensitive file and enable a default-deny firewall with a management exception. Warning: confirm the SSH allow rule is present before enabling UFW; if it is wrong you may lose access and must use the console or restore the snapshot. The `--force` flag avoids an interactive prompt; use it only after reviewing the rules with `sudo ufw status`. Each command requires `sudo`.

```bash
# Purpose: re-run the script and save the after report.
~/baseline-lab/baseline-check.sh | tee ~/baseline-lab/report-after.txt
diff -u ~/baseline-lab/report-before.txt ~/baseline-lab/report-after.txt
```

`diff -u` shows a unified difference between the two reports, making changes obvious. Expect the firewall section to change from inactive to active. If other sections changed unexpectedly, investigate before continuing.

```bash
# Purpose: verify each correction with a dedicated command.
sudo stat -c '%a %U %n' /etc/shadow
sudo ufw status verbose
ssh labuser@192.168.56.10 'echo baseline-access-ok'
```

The first command must report a restrictive mode such as `640` owned by root. The second must show an active firewall with deny-incoming defaults and the SSH exception. The third must succeed from the client, proving the management path survived. If SSH fails, use the console recovery path immediately.

## Expected Output

The first report shows `root` as the only UID 0 account, few or no world-writable files, the current SSH settings, UFW as inactive, and sensitive file modes. After corrections, the second report shows UFW active with the expected policy and SSH rule, and `diff` highlights the firewall change. The manual verifications confirm the file mode, firewall state, and continued SSH access. Because distributions vary, treat all example descriptions as expected behavior rather than captured output; the two reports from your VM are the real evidence.

## Technical Explanation

A baseline converts vague advice such as "harden the host" into a measurable list. Each check in the script corresponds to a control that supports a security principle: limiting UID 0 accounts supports least privilege, removing world-writable files protects integrity, restricting SSH protects remote access, default-deny firewalling reduces attack surface, and correct file modes protect confidentiality. The script does not fix anything by itself; it gathers evidence so a human can decide. This separation matters because automated remediation without review can break systems.

The script uses `awk`, `find`, `stat`, and service tools to read the same underlying facts as the earlier labs, but prints them in a consistent format. Consistency is what makes comparison possible: a report generated the same way every time can be diffed to reveal drift. The `tee` command preserves both immediate visibility and a saved artifact, which is useful when you need to attach evidence to a change record. Note that `sshd -T` requires `sudo` in some configurations because it reads privileged host keys; the script handles failure by printing a message rather than stopping.

Baselines derived from CIS Benchmarks are usually organised into levels. Level 1 recommendations are practical and low-risk, while Level 2 settings are stricter and may affect usability. This lab applies a deliberately small subset of Level 1 style checks, not a full benchmark. Real compliance requires a dedicated tool and careful scoping, because a benchmark contains hundreds of settings and some conflict with specific workloads. The value here is the method: define the expected state, measure it, correct deviations, verify, and repeat. That method is described in [[Hardening-Methodology]], [[Security-Baseline-Validation]], and [[System-Hardening-Automation]], and it supports the accountability objective in [[Accountability]].

## Verification Procedure

Confirm the final state and that both evidence files exist:

```bash
ls -l ~/baseline-lab/report-before.txt ~/baseline-lab/report-after.txt
sudo stat -c '%a %U %n' /etc/shadow
sudo ufw status verbose
~/baseline-lab/baseline-check.sh | grep -A3 'Firewall status'
```

Both reports must exist and differ in the firewall section. The shadow file must remain root-owned with a restrictive mode. UFW must be active with deny-incoming defaults. The final grep shows the live firewall section of a fresh run. Confirm SSH access one last time from the client before declaring the baseline applied.

## Common Errors

- Treating the teaching script as a full compliance scanner; it checks five controls only.
- Enabling the firewall without first confirming the SSH allow rule, causing lockout.
- Forgetting that `diff` requires two files with stable ordering, so variable timestamps can add noise.
- Changing a file mode without checking the owner, leaving a file restrictive but misowned.
- Skipping the "before" report, which removes your ability to detect what changed.

## Troubleshooting

If the script reports `sshd unavailable`, run `sudo sshd -T` directly to see the real error, often a missing host key or permission issue. If UFW reports inactive after `--force enable`, check `systemctl status ufw`. If SSH is blocked, use the console to run `sudo ufw disable`, correct the allow rule with `sudo ufw allow from 192.168.56.1 to any port 22 proto tcp`, and re-enable. If the reports look identical, confirm you actually ran the correction commands and that UFW started. For any unrecoverable state, restore the `pre-baseline` snapshot.

## Security Observations

A baseline is most useful when it is versioned and reviewed, because it records the organisation's decisions about acceptable risk. Applying this lab's subset shows how individual controls combine: file modes, account hygiene, remote access, and network filtering together produce a stronger posture than any single setting. The limitations are equally important. A point-in-time check cannot catch a fleeting malicious process, a baseline cannot replace patching, and an alerting system is needed to detect drift between checks. In a real programme these scripts run on a schedule, results feed a dashboard, and exceptions are documented with an owner and expiry. Those practices are expanded in [[Configuration-Drift]] and [[Patch-Lifecycle]].

## Cleanup Procedure

Undo the corrections and restore the snapshot:

```bash
sudo ufw disable
sudo ufw reset
sudo chmod 640 /etc/shadow
rm -rf ~/baseline-lab
```

`ufw disable` and `reset` remove the firewall changes, and the `chmod` restores the shadow file mode used by Ubuntu. Verification: `sudo ufw status verbose` should report inactive, and `stat -c '%a %n' /etc/shadow` should show a restrictive mode. Then shut down the VM and restore the `pre-baseline` snapshot to remove all lab state. Do not keep the practice script or reports in the VM for future labs.

## Questions

1. What is a security baseline, and why is it derived from a standard such as CIS Benchmarks?
2. Why should evidence gathering be separated from automatic remediation?
3. What does `diff` add to the baseline process?
4. Which of the five checks in the script supports least privilege, and how?
5. Name two limitations of a point-in-time baseline check.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-123: Guide to General Server Security](https://doi.org/10.6028/NIST.SP.800-123) — NIST, 2008. Accessed 2026-11-23.
- [Red Hat Enterprise Linux 9: Security documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9) — Red Hat. Accessed 2026-11-23.
- [ufw(8) — Linux manual page](https://man7.org/linux/man-pages/man8/ufw.8.html) — Linux man-pages project. Accessed 2026-11-23.
