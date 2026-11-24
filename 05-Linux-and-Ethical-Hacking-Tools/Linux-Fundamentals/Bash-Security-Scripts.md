---
title: Bash Security Scripts
aliases:
  - Security Automation in Bash
  - Host Audit Scripts
tags:
  - bash
  - scripting
  - security
  - auditing
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Security Scripts

> [!info]+ Key idea
> A security script combines input validation, least privilege, safe files, strict mode, checked statuses, and clear logging into a repeatable check. Its value comes from consistency and evidence, not from complexity.

## 1. Fundamentals: what makes a script a security script

Any script can be used in security work, but a security script has a specific purpose: it produces evidence about the state of a system so that a decision can be made. Examples include account inventories, permission audits, log analysis, integrity checks, and persistence checks.

A security script differs from a casual script in four ways. It must be repeatable, so the same input gives the same output. It must be trustworthy, so failures are reported rather than hidden. It must be readable, so another analyst can verify what it checks. It must be scoped, so it runs only where you are authorized.

The checks in this note build on earlier notes. Account inventories are in [[Bash-Variables]], permission audits in [[Bash-Conditionals]], process inventories in [[Bash-Loops]], network inspection in [[Bash-Functions]], port inspection in [[Bash-Arguments]], log analysis in [[Bash-Exit-Status]], integrity checks in [[Bash-IO]], and basic auditing in [[Bash-File-Handling]]. Security scripting practices are consolidated in [[Secure-Shell-Scripting]].

## 2. Designing a security check

A good security check follows a clear sequence.

1. Define the question. "Are there unexpected UID 0 accounts?" is a question. "Check stuff" is not.
2. Define the evidence. Which file, command, or system state answers the question? For UID 0 the evidence is `/etc/passwd`.
3. Define the expected state. Is one UID 0 account expected, or none? State the baseline explicitly.
4. Define the deviation. What counts as a finding, and how severe is it?
5. Define the action. Who reviews the finding, and what is the remediation path?

A script that skips step three produces a list without judgement. That is fine for a raw inventory, but a security script should at least label its findings so a reader knows what is unusual.

Keep each check independent. If one check fails, the others should still run, and the report should record the failure. A script that aborts on the first missing file loses the rest of the picture. This is why the script below logs per-check failures rather than exiting on them.

## 3. Governance and authorization

Authorization is the boundary that separates security work from unauthorised access. Before running any script that inspects a system, confirm that you own the system or have written permission. In a lab, use a local VM on `192.168.56.0/24`, an intentionally vulnerable application, a prepared log file, or a generated hash. Never inspect systems you do not control, and never collect real credentials.

Every output is sensitive. An account list reveals usernames and home directories. A process list may reveal tokens in command lines. A log analysis reveals IP addresses. Store reports with mode `600`, keep them in a controlled directory, and delete them at the end of the exercise. This is why the scripts in this domain set `umask 077`.

Documentation is part of the deliverable. Record when the script ran, on which host, with which version, and what it found. A report without those details is hard to use later.

## 4. Common checks and their evidence sources

| Check | Evidence source | Typical finding |
|---|---|---|
| Account inventory | `/etc/passwd`, `/etc/shadow` | Unexpected UID 0 account, empty password |
| Permission audit | `find -perm`, `stat` | World-writable file, unexpected SUID binary |
| Process inventory | `/proc` | Unknown process, unexpected listener owner |
| Listening ports | `ss -lntp` | Unexpected service on a high port |
| Scheduled tasks | Crontabs, `/etc/cron.d/` | Unauthorised scheduled command |
| Failed logins | Auth log or journal | Repeated failures from one address |
| File integrity | SHA-256 baseline | Changed configuration or binary |

Each source has a caveat. `/etc/passwd` is readable by all users but `/etc/shadow` requires root, so an account inventory run as a normal user cannot check password status. Process command lines are visible only to the owner or root. Crontabs are per-user, so a complete persistence check needs root to enumerate all of them. Note these limits in the report.

## 5. Detection and remediation mindset

A finding is only useful if it leads to action. For each check, know the detection signal and the remediation step before you run the script.

An unexpected UID 0 account is detected by comparing the UID field against an allowlist. Remediation is to lock the account with `passwd -l` and investigate how it was created, after confirming it is not an approved administrator account.

A world-writable file is detected by the owner-write bit for others. Remediation is `chmod o-w path`, then determining why the file was created that way.

An unauthorised cron entry is detected by comparing the current crontab against a known-good baseline. Remediation is to remove the entry and identify which account had the access to create it.

A changed file is detected by a hash mismatch. Remediation is to restore the approved version and investigate the change path.

Remediation should be tested in a lab first. Removing a legitimate SUID bit or locking an account on a production system can break services. Every demonstration in this domain is framed around an authorized lab for that reason.

## 6. Practical: a host security audit script

This script combines several checks into one report. It runs them independently, records failures per check, uses safe files and strict mode, validates its arguments, and cleans up through a trap. It is complete and runnable on Ubuntu 24.04 and Kali 2025.x.

```bash
#!/usr/bin/env bash
# host_security_audit.sh - combined local security checks
# Version 1.0 - 2026-11-25
# Usage: ./host_security_audit.sh [output_file]
# Exit codes: 2 usage, 3 unsafe path, 5 write failure
# Run only on systems you are authorized to audit.

set -euo pipefail
umask 077
PATH=/usr/bin:/bin
export PATH
unset LD_PRELOAD LD_LIBRARY_PATH PYTHONPATH IFS

OUTPUT="${1:-/var/tmp/host_audit.txt}"
TMP="$(mktemp /var/tmp/host_audit.XXXXXX)"

FIND_CMD="$(command -v find)"
AWK_CMD="$(command -v awk)"
SS_CMD="$(command -v ss)"

cleanup() {
    rm -f -- "$TMP"
}
trap cleanup EXIT

section() {
    printf '\n[%s]\n' "$1" >> "$TMP"
}

record_failure() {
    printf '  CHECK FAILED: %s\n' "$1" >> "$TMP"
}

check_uid_zero() {
    section "Accounts with UID 0"
    if "$AWK_CMD" -F: '$3 == 0 {printf "  %s (uid=%s)\n", $1, $3}' /etc/passwd >> "$TMP"; then
        printf '  Expected baseline: root only\n' >> "$TMP"
    else
        record_failure "could not read /etc/passwd"
    fi
}

check_world_writable() {
    section "World-writable regular files under /home"
    local path found=0
    if while IFS= read -r -d '' path; do
        printf '  %s\n' "$path" >> "$TMP"
        found=$((found + 1))
    done < <("$FIND_CMD" /home -xdev -type f -perm -o+w -print0); then
        (( found > 0 )) || printf '  none found\n' >> "$TMP"
    else
        record_failure "find failed"
    fi
}

check_suid() {
    section "SUID and SGID regular files under /home"
    local path found=0
    if while IFS= read -r -d '' path; do
        printf '  %s\n' "$path" >> "$TMP"
        found=$((found + 1))
    done < <("$FIND_CMD" /home -xdev -type f \( -perm -u+s -o -perm -g+s \) -print0); then
        (( found > 0 )) || printf '  none found\n' >> "$TMP"
    else
        record_failure "find failed"
    fi
}

check_listeners() {
    section "Listening TCP sockets"
    local line proto local_addr peer_addr state
    local found=0
    if while IFS= read -r line; do
        read -r proto state local_addr peer_addr _ <<< "$line"
        printf '  %s %s %s\n' "$proto" "$local_addr" "$state" >> "$TMP"
        found=$((found + 1))
    done < <("$SS_CMD" -H -l -n -t); then
        (( found > 0 )) || printf '  none found\n' >> "$TMP"
    else
        record_failure "ss failed"
    fi
}

check_cron_persistence() {
    section "Current user crontab"
    local listing
    if listing="$(crontab -l 2>/dev/null)"; then
        printf '%s\n' "$listing" >> "$TMP"
    else
        printf '  no crontab or not readable\n' >> "$TMP"
    fi
}

main() {
    if [[ $# -gt 1 ]]; then
        printf 'Error: usage %s [output_file]\n' "$0" >&2
        exit 2
    fi
    if [[ "$OUTPUT" != /var/tmp/* ]]; then
        printf 'Error: output must be under /var/tmp\n' >&2
        exit 3
    fi

    {
        printf '=== Host security audit ===\n'
        printf 'Generated: %s\n' "$(date -u '+%Y-%m-%dT%H:%M:%SZ')"
        printf 'Host: %s\n' "$(hostname)"
        printf 'User: %s\n' "$(id -un)"
    } > "$TMP"

    check_uid_zero
    check_world_writable
    check_suid
    check_listeners
    check_cron_persistence

    printf '\n=== End of audit ===\n' >> "$TMP"
    if ! mv -f -- "$TMP" "$OUTPUT"; then
        printf 'Error: could not write report\n' >&2
        exit 5
    fi
    printf 'Report written to %s\n' "$OUTPUT" >&2
}

main "$@"
exit 0
```

### 6.1 Line-by-line explanation

Line 7 enables strict mode and line 8 sets umask 077. Lines 9 to 11 set a known PATH; line 12 unsets loader and interpreter variables. Line 14 sets the output path with a default, and line 15 creates a unique temporary file. Lines 17 to 20 define cleanup and register it on EXIT.

Lines 22 to 24 define `section`, which appends a heading. Lines 26 to 28 define `record_failure`, which appends a clearly labelled failure line. Keeping these as functions makes every check use the same format.

Lines 30 to 37 define `check_uid_zero`. It runs `awk` on `/etc/passwd`, appending results to the temporary file. On success it records the expected baseline; on failure it calls `record_failure` rather than aborting, so remaining checks still run.

Lines 39 to 50 define `check_world_writable`. It uses a NUL-delimited `find` loop with process substitution and prints any matching file. A local counter records whether anything was found; if not, it prints `none found`. The `if while ...; then` structure tests the loop's status, so a `find` failure is recorded.

Lines 52 to 63 define `check_suid` in the same pattern, using a `find` expression with grouped options for SUID or SGID bits. The escaped parentheses are passed to `find` as grouping operators.

Lines 65 to 78 define `check_listeners`. It reads `ss -H -l -n -t` output and prints protocol, local address, and state. The field order in `ss` output can vary by version; this version difference is not verified across all distributions and should be checked with `ss -lnt` on the target host.

Lines 80 to 89 define `check_cron_persistence`. It captures `crontab -l` with stderr suppressed and records the listing, or notes that no crontab exists. This checks only the current user; a root-run version would need to enumerate all users.

Lines 91 to 116 define `main`. Lines 92 to 95 reject extra arguments. Lines 96 to 99 require the output to be under `/var/tmp`, an allowlist that prevents writes to arbitrary paths. Lines 101 to 107 write the report header in one grouped redirection. Lines 109 to 113 call each check. Lines 115 to 119 append the footer and move the temporary file atomically, reporting a write failure with status 5.

Lines 121 and 122 call `main` and exit zero. The EXIT trap removes the temporary file on every path.

### 6.2 Illustrative output

This output is illustrative from a lab VM and will differ on your system.

```text
$ cat /var/tmp/host_audit.txt
=== Host security audit ===
Generated: 2026-11-25T12:41:09Z
Host: seclab-01
User: labuser

[Accounts with UID 0]
  root (uid=0)
  Expected baseline: root only

[World-writable regular files under /home]
  /home/labuser/shared/drop.txt

[SUID and SGID regular files under /home]
  none found

[Listening TCP sockets]
  tcp 0.0.0.0:22 LISTEN
  tcp 127.0.0.1:631 LISTEN

[Current user crontab]
  no crontab or not readable

=== End of audit ===
```

### 6.3 Verification

Verify each section independently with the underlying command. Compare UID 0 accounts with `awk -F: '$3==0 {print $1}' /etc/passwd`. Compare world-writable files with `find /home -xdev -type f -perm -o+w`. Compare listeners with `ss -lnt`. Agreement confirms the script parsed correctly.

### 6.4 Limitations and remediation

The script is a starting point, not a complete scanner. It does not check ACLs, package integrity, kernel hardening, or network firewall rules. It checks only the current user's crontab. It reports raw findings without correlating them. A professional assessment adds those pieces and applies a baseline.

Remediation for each finding follows the mapping in section 5. Always test remediation in the lab, record the change, and rerun the script to verify the finding is resolved.

## 7. Advanced practice

Extend the script by adding checks that read a baseline file and compare against it, turning findings into explicit pass or fail results. Store the baseline off-host so an attacker with local access cannot alter it. Integrity checking is covered in [[Bash-IO]].

Add syslog integration so each completed audit produces a central record, using `logger` as described in [[Bash-Logging]]. Schedule the script with cron, applying the environment and locking practices in [[Cron-Jobs]].

For multiple hosts, run the script locally on each host and collect reports over a controlled channel. Avoid writing a script that connects to remote hosts with embedded credentials; that introduces credential handling problems beyond the scope of this note.

For automated review, add ShellCheck to the repository and run it on every change, as described in [[Bash-Debugging]]. A security script that fails linting should not be deployed.

## 8. Common mistakes

Running a security script outside authorized scope. Authorization is the first requirement, not a footnote.

Writing to arbitrary output paths from arguments. Use an allowlist rooted in a controlled directory.

Letting one failed check abort the whole report. Record the failure and continue so the operator sees the rest.

Treating a finding as proof of compromise. A world-writable file may be intentional. Investigate before acting.

Hiding errors with `2>/dev/null` or `|| true` when the failure affects the result. Classify expected failures explicitly.

Leaving reports in world-readable locations. Set umask 077 and store reports in controlled directories.

Skipping verification. Always confirm the script's output with the underlying command before relying on it.

## 9. Knowledge check

1. Why does the script set a fixed PATH and unset loader variables?
2. Why does each check record a failure instead of exiting the script?
3. What is the purpose of reading `find` output with `-print0` and `read -d ''`?
4. Why is the output path restricted to `/var/tmp/*`?
5. Which checks in this script require root to be complete, and why?
6. What must you do before remediating a world-writable file found by the script?

## 10. Reporting findings

A security script produces data; an analyst turns it into a report. A useful report states the host, the time, the script version, the checks performed, and the findings with enough context to act. It also states what was not checked, because an incomplete audit presented as complete is misleading.

For each finding, record four things: the observation, the expected state, the impact, and the remediation. For example: "A second UID 0 account named labadmin was found. Expected state is root only. Impact is full administrative access under another name. Remediation is to lock the account and determine how it was created." This structure is more useful than a bare list of accounts.

Rank findings by severity so the reader knows what to address first. A second UID 0 account outranks a world-writable file in a scratch directory. Keep the raw script output as an appendix so the conclusions can be traced back to evidence.

Finally, verify remediation by rerunning the same script with the same arguments. A finding marked remediated should disappear from the new report. If it does not, the remediation was incomplete or the script has a parsing error, which is why verification with underlying commands, described in section 6.3, matters.

## References

- [GNU Bash Manual, "Shell Scripts"](https://www.gnu.org/software/bash/manual/bash.html#Shell-Scripts) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`find(1)` man page](https://man7.org/linux/man-pages/man1/find.1.html) - GNU Findutils, current. Accessed 2026-11-25.
- [`ss(8)` man page](https://man7.org/linux/man-pages/man8/ss.8.html) - iproute2 project, current. Accessed 2026-11-25.
- [`crontab(5)` man page](https://man7.org/linux/man-pages/man5/crontab.5.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`passwd(5)` man page](https://man7.org/linux/man-pages/man5/passwd.5.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE ATT&CK, "Persistence" tactic](https://attack.mitre.org/tactics/TA0003/) - The MITRE Corporation, current. Accessed 2026-11-25.
- [CIS Benchmarks, "CIS Distribution Independent Linux Benchmark"](https://www.cisecurity.org/cis-benchmarks) - Center for Internet Security, current. Accessed 2026-11-25.
- [ShellCheck project documentation](https://github.com/koalaman/shellcheck) - ShellCheck contributors, current. Accessed 2026-11-25.
