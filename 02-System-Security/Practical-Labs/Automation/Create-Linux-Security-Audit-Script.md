---
title: Create Linux Security Audit Script
aliases:
  - Bash Security Audit Script Lab
  - Linux Audit Automation Lab
tags:
  - system-security
  - automation
  - bash
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Create Linux Security Audit Script

> [!info]+ Key idea
>
> A reusable audit script turns a checklist into a repeatable measurement. In this lab you will write a read-only Bash script that checks common Linux hardening controls, prints PASS/WARN/FAIL for each, and exits with a status that automation can act on — then test its parsing with dummy data.

## Lab Title

Create Linux Security Audit Script — writing a read-only Bash security audit with clearly explained checks, a self-test, and a cleanup step.

## Objective

By the end of this lab you will be able to:

1. List the properties of a good audit script: read-only by default, explicit checks, clear output, and meaningful exit codes.
2. Write a Bash script that checks accounts, permissions, SSH, firewall, logging, and time synchronisation.
3. Explain every important line, including functions, conditionals, and privilege handling.
4. Run the script, interpret results, and verify its parsing against dummy data.
5. Clean up all artifacts and understand when to extend the script.

The automation context is in [[System-Hardening-Automation]] and [[Automate-Security-Checks]]; the control list follows [[CIS-Benchmarks]] and [[Security-Baseline-Validation]].

## Difficulty Level

Intermediate. You should know basic Bash (`if`, functions, variables) and be comfortable with `sudo`.

## Required Knowledge

You should understand:

- That a script can be read-only: it gathers facts and prints them but never calls a modifying command.
- What an exit code is and how `0` usually means success.
- Basic Linux security settings: file permissions, SSH configuration, a host firewall, audit logging.
- Why scripts should fail gracefully when a tool or file is missing.

## Required Tools

- An Ubuntu 24.04 LTS VM (works on Debian stable and Rocky Linux 9 with small differences).
- Bash, standard coreutils, `sudo`, OpenSSH, `ufw` or `nftables`, `auditd`, and `systemd-timesyncd` or another time sync service.
- A text editor.
- A VM snapshot taken before the lab.

No third-party auditing tool is required; this is a do-it-yourself script so you can see exactly how checks work.

## Lab Environment

> [!warning]+ Isolate the lab
>
> Use a local VM you own, on a host-only or internal network. Take a snapshot first. Use a lab-only account with a dummy password. The script is read-only, but run it only in the lab. Do not publish its output, which describes your host's configuration.

Assumed environment:

- OS: Ubuntu 24.04 LTS.
- User: `labuser` with `sudo` rights.
- Working folder: `~/audit-script-lab`.
- Network: `192.168.56.0/24` host-only (illustrative).

## Network and System Architecture

The script reads local configuration and command output, writes nothing to the system, and prints a summary to the terminal. A log file can be produced in the user's home folder for comparison over time.

```mermaid
flowchart LR
    A["audit.sh"] --> B["Account checks<br/>/etc/passwd, chage"]
    A --> C["Permission checks<br/>stat on /etc files"]
    A --> D["SSH config check<br/>/etc/ssh/sshd_config"]
    A --> E["Service checks<br/>systemctl, ufw, auditd"]
    B --> F["PASS / WARN / FAIL per check"]
    C --> F
    D --> F
    E --> F
    F --> G["Summary + exit code"]
    G --> H["Optional log in home folder"]
```

The left node is the script, the middle nodes are check groups, and the right side shows the output contract. Notice there is no "write to system" node: the script only writes its own report.

## Safety Requirements

- Keep the script read-only: use inspection commands only, never `systemctl stop`, `chmod`, or package installation.
- Use `sudo` only for checks that need it, and explain each elevated command.
- Treat the output as sensitive configuration data; keep it in the lab.
- Do not run the script on production systems while learning.
- Clean up the script and logs at the end.

## Initial System State

Create the working folder and confirm tools:

```bash
# Purpose: create the lab folder and confirm key commands exist.
mkdir -p ~/audit-script-lab
cd ~/audit-script-lab
for cmd in stat chage systemctl sshd ufw auditpol timedatectl; do
    command -v "$cmd" >/dev/null 2>&1 && echo "$cmd: present" || echo "$cmd: absent"
done
```

`command -v` checks whether a command is available without running it. `auditpol` is Windows-only and will correctly show absent on Linux; its presence in the list is harmless.

## Step-by-Step Procedure

1. Write the audit script with a check framework and seven checks.
2. Make it executable and run it with `sudo` for full coverage.
3. Read the output and investigate one WARN or FAIL.
4. Verify the parser with dummy data in a temporary folder.
5. Confirm the exit-code behaviour.
6. Clean up.

## Commands and Scripts

Save the complete script as `~/audit-script-lab/audit.sh`:

```bash
#!/usr/bin/env bash
# audit.sh — read-only Linux security audit for an authorized lab VM.
# It gathers facts and prints results. It never modifies system state.

# Line 1: fail safely on errors, unset variables, and pipeline failures.
set -uo pipefail

# Line 2: counters so the summary can report how each check turned out.
PASS=0; WARN=0; FAIL=0

# Line 3: a helper that prints a labelled result and increments a counter.
# Usage: report PASS "description" or report FAIL "description"
report() {
    local status="$1"; local message="$2"
    printf '%-6s %s\n' "$status" "$message"
    case "$status" in
        PASS) PASS=$((PASS + 1)) ;;
        WARN) WARN=$((WARN + 1)) ;;
        FAIL) FAIL=$((FAIL + 1)) ;;
    esac
}

# Line 4: check 1 - no accounts other than root should have UID 0.
# awk splits /etc/passwd on ':' and prints login names whose UID field is 0.
uid_zero=$(awk -F: '$3 == 0 {print $1}' /etc/passwd | grep -v '^root$' || true)
if [[ -z "$uid_zero" ]]; then
    report PASS "UID 0 accounts limited to root"
else
    report FAIL "extra UID 0 accounts: $uid_zero"
fi

# Line 5: check 2 - critical files should not be world-writable.
# stat -c %a prints the permission bits in octal form.
for file in /etc/passwd /etc/shadow /etc/sudoers; do
    if [[ -r "$file" ]]; then
        mode=$(stat -c '%a' "$file" 2>/dev/null || echo "unknown")
        case "$mode" in
            *2|*3|*6|*7) report FAIL "$file is world-writable (mode $mode)" ;;
            *)           report PASS "$file not world-writable (mode $mode)" ;;
        esac
    else
        report WARN "$file not readable (run with sudo for full coverage)"
    fi
done

# Line 6: check 3 - SSH should not permit direct root login.
# grep -E finds a setting; the fallback value handles a missing file.
ssh_cfg="/etc/ssh/sshd_config"
if [[ -r "$ssh_cfg" ]]; then
    if grep -Eq '^[[:space:]]*PermitRootLogin[[:space:]]+(yes|prohibit-password|without-password)' "$ssh_cfg"; then
        report FAIL "SSH permits root login"
    elif grep -Eq '^[[:space:]]*PermitRootLogin[[:space:]]+no' "$ssh_cfg"; then
        report PASS "SSH root login disabled"
    else
        report WARN "PermitRootLogin not explicit; verify effective value with sshd -T"
    fi
else
    report WARN "SSH configuration not readable"
fi

# Line 7: check 4 - password aging should be enforced for lab users.
# chage -l prints aging details; we look for a maximum days value.
if command -v chage >/dev/null 2>&1; then
    maxdays=$(chage -l labuser 2>/dev/null | grep 'Maximum number of days' | cut -d: -f2 | tr -d ' ')
    if [[ "$maxdays" =~ ^[0-9]+$ ]] && (( maxdays > 0 && maxdays < 99999 )); then
        report PASS "labuser password max age is $maxdays days"
    else
        report WARN "labuser password max age not enforced (value: ${maxdays:-unknown})"
    fi
else
    report WARN "chage unavailable"
fi

# Line 8: check 5 - a host firewall should be active.
if command -v ufw >/dev/null 2>&1 && sudo ufw status 2>/dev/null | grep -q '^Status: active'; then
    report PASS "ufw is active"
elif systemctl is-active --quiet nftables 2>/dev/null || systemctl is-active --quiet firewalld 2>/dev/null; then
    report PASS "a host firewall service is active"
else
    report WARN "no active host firewall detected"
fi

# Line 9: check 6 - audit logging should be running.
if systemctl is-active --quiet auditd 2>/dev/null; then
    report PASS "auditd is active"
else
    report WARN "auditd is not active"
fi

# Line 10: check 7 - time synchronisation should be active for reliable logs.
if timedatectl status 2>/dev/null | grep -Eq 'NTP service: active|System clock synchronized: yes'; then
    report PASS "time synchronization active"
else
    report WARN "time synchronization not confirmed"
fi

# Line 11: summary and exit status. Non-zero if any FAIL was recorded.
echo "--- Summary: PASS=$PASS WARN=$WARN FAIL=$FAIL ---"
[[ $FAIL -eq 0 ]]
```

Explanation of the important lines:

- `set -uo pipefail` omits `-e` on purpose: a single failed check should not abort the whole audit. The `|| true` additions prevent expected non-matches from ending the script.
- The `report` function uses `local` for variables and `case` to increment the correct counter, so output and accounting stay consistent.
- `awk -F: '$3 == 0'` inspects `/etc/passwd`; multiple UID 0 accounts can indicate a hidden privileged account.
- `stat -c '%a'` prints octal permissions; the `case` pattern checks whether the last digit (others' write bit) is 2, 3, 6, or 7.
- `grep -Eq` uses extended regular expressions; `[[:space:]]*` tolerates leading indentation in `sshd_config`.
- `systemctl is-active --quiet` returns success only when the service is running and prints nothing, which keeps output tidy.
- The final `[[ $FAIL -eq 0 ]]` is the last command, so its status becomes the script's exit code: 0 when no failures, 1 otherwise.

Make it executable and run it:

```bash
# Purpose: grant execute permission and run the read-only audit.
chmod u+x ~/audit-script-lab/audit.sh
sudo ~/audit-script-lab/audit.sh | tee ~/audit-script-lab/audit-results.txt
echo "audit exit=${PIPESTATUS[0]}"
```

`sudo` gives full coverage; `tee` saves a copy. `PIPESTATUS[0]` captures the script's exit code rather than `tee`'s.

## Expected Output

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
PASS   UID 0 accounts limited to root
PASS   /etc/passwd not world-writable (mode 644)
WARN   /etc/shadow not readable (run with sudo for full coverage)
WARN   PermitRootLogin not explicit; verify effective value with sshd -T
WARN   labuser password max age not enforced (value: 99999)
PASS   ufw is active
WARN   auditd is not active
PASS   time synchronization active
--- Summary: PASS=4 WARN=4 FAIL=0 ---
audit exit=0
```

Warnings are normal on a fresh VM; they identify items to investigate, not necessarily defects.

## Technical Explanation

An audit script encodes a checklist so the same checks run the same way every time. That repeatability matters because manual checks drift: a person may skip a step or interpret it differently. The script also produces evidence, in the form of labelled results, which can be compared across runs to detect configuration drift; see [[Configuration-Drift]] and [[Security-Baseline-Validation]].

The checks chosen here map to common baseline guidance. UID 0 uniqueness prevents hidden privileged accounts. File permissions on `/etc/passwd`, `/etc/shadow`, and `/etc/sudoers` protect authentication and privilege data. SSH root-login settings reduce remote attack surface. Password aging, a host firewall, audit logging, and time sync cover authentication, network defence, detection, and evidence quality respectively. Together they are a small but genuine subset of a baseline such as those described in [[CIS-Benchmarks]].

The script is deliberately read-only. It uses only `awk`, `grep`, `stat`, `chage`, `systemctl`, and `timedatectl` in query mode. That makes it safe to run on a lab host without fear of breaking anything, and it models the principle that measurement should be separate from remediation. When you do add remediation, it should be a separate, reviewed step with a rollback plan.

Limitations are important. Text parsing can be fooled by unusual configuration syntax; for example, `sshd_config` may include an `Include` directive whose files also set `PermitRootLogin`. The script's WARN in that case is honest. A more robust approach uses `sshd -T` to get the effective configuration. Similarly, a script cannot tell whether a control is appropriate for the host's role—it reports facts, not judgements.

## Verification Procedure

Verify the parser with dummy data in a temporary folder, so you know the logic works independently of the host:

```bash
# Purpose: self-test the UID 0 parsing with invented passwd-style lines.
tmp=$(mktemp -d)
printf '%s\n' 'root:x:0:0:root:/root:/bin/bash' 'labuser:x:1000:1000:Lab User:/home/labuser:/bin/bash' > "$tmp/passwd"
awk -F: '$3 == 0 {print $1}' "$tmp/passwd" | grep -v '^root$' || echo "self-test PASS: no extra UID 0 accounts"
printf '%s\n' 'root:x:0:0:root:/root:/bin/bash' 'backdoor:x:0:0:test:/tmp:/bin/bash' > "$tmp/passwd2"
extra=$(awk -F: '$3 == 0 {print $1}' "$tmp/passwd2" | grep -v '^root$' || true)
test "$extra" = "backdoor" && echo "self-test PASS: extra UID 0 detected"
rm -rf "$tmp"
```

The first dummy file contains only `root` with UID 0; the second adds a fake `backdoor` account. Detecting the second proves the check would catch a real issue.

Verify the exit-code contract:

```bash
# Purpose: confirm a FAIL produces a non-zero exit status.
sudo ~/audit-script-lab/audit.sh >/dev/null 2>&1
echo "clean run exit=$?"
```

A run with no FAIL lines should exit 0. To test the failure path, temporarily point the script at a dummy passwd file containing an extra UID 0 account by editing the `/etc/passwd` reference to `$tmp/passwd2`; confirm the exit becomes 1, then restore the original line.

## Common Errors

- `sudo: ufw: command not found` inside a test: Ubuntu Server may not install ufw by default. The script handles this with a WARN; install it only if you intend to use a firewall.
- `chage: user 'labuser' does not exist`: create the lab user or change the username in the script to an existing account.
- Every check returns WARN: you likely ran the script without `sudo`. Re-run elevated.
- `set -u` error about an unset variable: a command substitution returned nothing where a value was expected. Add a default with `${var:-unknown}` as the script does for `maxdays`.

## Troubleshooting

Run the script with `bash -x` to trace each command: `sudo bash -x ~/audit-script-lab/audit.sh`. For a specific check, execute its single command at the prompt first. For example, run `grep -E '^PermitRootLogin' /etc/ssh/sshd_config` to see why the SSH check returned WARN. If you want to keep history, add a timestamp to the log filename using `date +%Y%m%d-%H%M%S` and store logs in a dedicated folder inside the lab.

## Security Observations

Automation changes the economics of auditing: a check that takes seconds can run on many hosts and be compared centrally. That is the foundation of [[System-Hardening-Automation]] and [[Automate-Security-Checks]]. The script also demonstrates separation of concerns; detection is independent of remediation, so a false positive in a check cannot accidentally change the system.

Be aware that scripts become part of your security surface. If an attacker can edit the audit script, they can make it report everything as PASS. Protect scripts with appropriate file ownership and permissions, and review changes to them. In an enterprise, audit scripts are signed or stored in version control with review, which relates to [[Supply-Chain-Security]].

## Cleanup Procedure

```bash
# Purpose: remove the audit script and all generated logs.
rm -f ~/audit-script-lab/audit.sh ~/audit-script-lab/audit-results.txt
rmdir ~/audit-script-lab 2>/dev/null || true
```

Confirm cleanup:

```bash
# Purpose: verify no lab artifacts remain.
test ! -d ~/audit-script-lab && echo "cleanup complete"
```

The script changed no system settings, so no rollback is needed. If you took a snapshot and want the exact original state, revert to it.

## Questions

1. Why does the script omit `-e` from `set -euo pipefail` and use `|| true` in places?
2. Explain what `stat -c '%a'` returns and how the `case` pattern detects world-writable files.
3. Why is the audit script read-only, and how does that support safe learning?
4. What is a false positive in the context of the SSH check, and how could you reduce it?
5. Why should audit scripts be protected from unauthorised modification?

## References

- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/) — Free Software Foundation, current (Bash 5.x). Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [OpenSSH sshd_config manual](https://man.openbsd.org/sshd_config) — OpenBSD project, current. Accessed 2026-11-23.
- [stat(1) — Linux manual page](https://man7.org/linux/man-pages/man1/stat.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
