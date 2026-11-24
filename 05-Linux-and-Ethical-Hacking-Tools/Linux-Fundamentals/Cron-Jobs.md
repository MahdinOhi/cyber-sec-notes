---
title: Cron Jobs
aliases:
  - crontab
  - Scheduled Bash Jobs
tags:
  - bash
  - scripting
  - cron
  - automation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Cron Jobs

> [!info]+ Key idea
> Cron runs commands on a schedule, but it starts them in a minimal environment with no interactive shell setup. A cron-safe script uses absolute paths, sets its own PATH, redirects all output, and locks itself against overlapping runs.

## 1. Fundamentals: what cron is

Cron is a daemon (a background service) that wakes once a minute and checks whether any scheduled jobs are due. A daemon is a program that runs without a terminal. Each scheduled job is called a cron job. Users define jobs in a crontab, a text file with one job per line.

A crontab line has five time fields followed by a command:

```text
minute hour day-of-month month day-of-week command
```

The fields are:

| Field | Range | Meaning |
|---|---|---|
| minute | 0-59 | Minute of the hour |
| hour | 0-23 | Hour of the day |
| day-of-month | 1-31 | Day of the month |
| month | 1-12 | Month |
| day-of-week | 0-7 | Day of the week, 0 and 7 are Sunday |

An asterisk means every value. A comma separates a list, a hyphen gives a range, and a slash sets a step. For example:

```text
0 2 * * * /usr/local/bin/backup.sh
*/15 * * * * /usr/local/bin/check_ports.sh
30 3 * * 1-5 /usr/local/bin/report.sh
```

The first runs at 02:00 every day. The second runs every fifteen minutes. The third runs at 03:30 on weekdays.

Special strings replace the five fields for common schedules: `@reboot`, `@hourly`, `@daily`, `@weekly`, `@monthly`, and `@yearly`. They are convenient but less explicit.

There are two kinds of crontab. A user crontab belongs to an account and is edited with `crontab -e`. It runs with that account's privileges. A system crontab lives in `/etc/crontab` or `/etc/cron.d/` and includes an extra user field between the schedule and the command, specifying which account runs it. System jobs require root to edit.

Cron is essential for security automation because it provides repeatability: a check runs at the same time every day whether or not anyone remembers it. It is also a common persistence mechanism used by attackers, which is why auditing crontabs is part of a security audit.

## 2. Managing crontabs

The basic commands are:

```bash
crontab -l              # list the current user's jobs
crontab -e              # edit the current user's jobs
crontab -r              # remove the current user's crontab
sudo crontab -l -u root # list root's jobs
```

`crontab -e` opens an editor and installs the file only when you save a valid crontab. Cron validates the syntax before installing; an invalid line is rejected with an error. To install from a file, use `crontab jobs.txt`. To capture an existing crontab for backup, use `crontab -l > crontab_backup.txt`.

Cron logs job execution through syslog. On systemd distributions, use `journalctl -u cron` or `journalctl -u crond` depending on the package. On Debian-based systems with rsyslog, entries often appear in `/var/log/syslog` with the tag `CRON`.

> [!important]+ Authorized use only
> Adding a cron job changes system behaviour. Do this only on a lab VM you own or a system where you have explicit authorization. Remove test jobs during cleanup.

## 3. Technical internals: the cron environment

This is the most important and most misunderstood part of cron. When cron starts a job, it does not run a login shell. It does not read `.bashrc`, `.bash_profile`, or `/etc/profile`. The job runs with a minimal environment that typically includes only:

- `HOME`, set to the home directory of the crontab owner.
- `SHELL`, usually `/bin/sh`.
- `PATH`, often just `/usr/bin:/bin`.
- `LOGNAME` and `USER`, set to the crontab owner.

Variables exported in your interactive shell are not present. Aliases and shell functions are not defined. `PATH` is shorter than in an interactive session, so a command that works at the terminal may fail under cron with status 127. This is the classic cron failure.

The shell used is `/bin/sh` by default, not Bash. On Debian and Ubuntu, `/bin/sh` is usually dash, a POSIX shell without arrays, `[[ ]]`, or process substitution. A script written for Bash will fail if cron runs it directly with `sh`. Always give scripts a Bash shebang and call them by path, or set `SHELL=/bin/bash` in the crontab.

The working directory for a cron job is the user's home directory, not the directory containing the script. Relative paths therefore resolve unexpectedly. Use absolute paths everywhere.

Percent signs have special meaning in a crontab. An unescaped `%` starts standard input for the command. To use a literal percent sign, escape it as `\%`. This matters for `date` format strings such as `+\%Y-\%m-\%d` in a crontab command. Putting the format inside a script avoids the problem entirely.

Any output a cron job writes to stdout or stderr is collected and mailed to the crontab owner, or to the address set by `MAILTO`. If mail is not configured on a lab VM, the output is lost or creates local mail spool files. Redirect output explicitly to a log file.

## 4. Security analysis

Cron is a privileged execution path and must be treated as such.

First, the PATH problem is also a security issue. A short PATH is safer than a long one because it reduces the chance of executing a malicious program earlier in the search order. A script run from cron should set an explicit PATH or use absolute paths, as taught in [[Secure-Shell-Scripting]]. Never add a world-writable directory to PATH.

Second, file permissions matter. A crontab file should be owned by the user and not writable by others. A job that runs as root must call only scripts in root-owned directories that ordinary users cannot modify. Otherwise a user who can edit the script gains root privileges at the next scheduled run. Use `chown root:root` and `chmod 755` or stricter on script files.

Third, overlapping runs cause corruption. If a job takes longer than its interval, two instances can run simultaneously and write the same files. Use `flock` to ensure only one instance runs, as shown below.

Fourth, secrets in cron are exposed. Environment variables in a crontab are visible to anyone who can read the crontab and to every process the job starts. Do not place passwords in crontab entries. Use a protected configuration file with mode `600`, or a secrets manager.

Fifth, cron is a persistence technique used by attackers. A malicious crontab entry in a user's crontab, `/etc/cron.d/`, or `/etc/crontab` re-establishes access after reboot. Detection is part of [[Bash-Security-Scripts]]: enumerate all crontabs and compare against a known-good baseline.

> [!warning]+ Authorized lab only
> The examples below modify a user crontab on the local host. Perform them only on a lab VM you own. Do not schedule jobs on systems you do not control, and remove all test jobs during cleanup.

## 5. Practical: a cron-safe audit script

This script is designed to run from cron. It sets its own PATH, uses absolute paths, locks against overlap, validates input, logs to a file with timestamps, and cleans up through a trap. It is complete and runnable.

```bash
#!/usr/bin/env bash
# cron_audit.sh - cron-safe scheduled audit of local accounts
# Version 1.0 - 2026-11-25
# Usage: cron_audit.sh [output_file]
# Run only on systems you are authorized to audit.

set -euo pipefail
umask 077

PATH=/usr/bin:/bin
export PATH

OUTPUT="${1:-/var/tmp/cron_audit.txt}"
LOCK_FILE="/var/tmp/cron_audit.lock"
LOG_FILE="/var/tmp/cron_audit.log"

exec 9> "$LOCK_FILE"
if ! flock -n 9; then
    printf '%s another instance is running\n' "$(date -u '+%Y-%m-%dT%H:%M:%SZ')" >> "$LOG_FILE"
    exit 0
fi

TMP="$(mktemp /var/tmp/cron_audit.XXXXXX)"
cleanup() {
    rm -f -- "$TMP"
}
trap cleanup EXIT

log() {
    printf '%s %s\n' "$(date -u '+%Y-%m-%dT%H:%M:%SZ')" "$*" >> "$LOG_FILE"
}

main() {
    log "audit started"
    if [[ ! -r /etc/passwd ]]; then
        log "ERROR passwd not readable"
        exit 3
    fi
    {
        printf '=== Scheduled account audit ===\n'
        printf 'Generated: %s\n' "$(date -u '+%Y-%m-%dT%H:%M:%SZ')"
        printf 'Host: %s\n' "$(hostname)"
        printf '\nUID 0 accounts:\n'
        awk -F: '$3 == 0 {printf "  %s\n", $1}' /etc/passwd
    } > "$TMP"
    mv -f -- "$TMP" "$OUTPUT"
    log "audit completed, report at $OUTPUT"
}

main "$@"
exit 0
```

### 5.1 Line-by-line explanation

Line 7 enables strict mode and line 8 sets a restrictive umask. Lines 10 and 11 set and export a known PATH, which removes dependence on cron's environment and prevents unexpected commands from being found.

Lines 13 to 15 set the output, lock, and log paths to absolute locations under `/var/tmp`.

Line 17 opens descriptor 9 on the lock file in write mode. Line 18 attempts a non-blocking lock with `flock -n 9`. If another instance holds the lock, the script logs the event and exits with status 0 so cron does not treat an expected overlap as a failure. Line 21 prints to stderr, which is redirected by the crontab as shown below; the explicit `>> "$LOG_FILE"` keeps a record regardless.

Line 23 creates a unique temporary file. Lines 24 to 27 define an EXIT trap that removes it.

Lines 29 to 31 define `log`, which writes a UTC timestamp and message to the log file.

Lines 33 to 47 define `main`. It logs the start, checks readability of the account database, writes a report to the temporary file using a grouped redirection, moves it atomically to the output path, and logs completion. Logging each stage gives visibility into scheduled execution.

Lines 49 and 50 call `main` and exit successfully. The lock is released automatically when the script exits and closes descriptor 9.

### 5.2 Installing the cron job

To run the script every day at 02:15 and capture all output, add this line to the crontab:

```text
15 2 * * * /usr/local/bin/cron_audit.sh >> /var/tmp/cron_audit.stdout 2>&1
```

After copying the script to `/usr/local/bin/cron_audit.sh`, set its ownership and permissions:

```bash
sudo install -m 755 -o root -g root cron_audit.sh /usr/local/bin/cron_audit.sh
crontab -l
```

To edit, run `crontab -e` and add the line. To verify, check `crontab -l` and inspect `/var/tmp/cron_audit.log` after the scheduled time. For a faster test, change the schedule to run one minute from now, then restore it.

### 5.3 Illustrative output

This output is illustrative from a lab VM.

```text
$ cat /var/tmp/cron_audit.log
2026-11-25T02:15:01Z audit started
2026-11-25T02:15:01Z audit completed, report at /var/tmp/cron_audit.txt

$ cat /var/tmp/cron_audit.txt
=== Scheduled account audit ===
Generated: 2026-11-25T02:15:01Z
Host: seclab-01

UID 0 accounts:
  root
```

### 5.4 Cleanup

Remove the test crontab line with `crontab -e` or restore a saved copy with `crontab crontab_backup.txt`. Delete the test script and the output files from `/var/tmp`. Leaving scheduled jobs behind is a common lab mistake.

## 6. Advanced practice

Systemd timers are an alternative to cron on modern distributions. A timer unit triggers a service unit and offers better logging through journald, dependency handling, and monotonic timers. For a lab VM using systemd, a timer is worth learning, but cron remains widespread and is still present for compatibility.

Anacron handles jobs on systems that are not always powered on. It runs missed jobs after boot, which cron does not do. Debian-based desktop installations often use `/etc/cron.daily/` with anacron-style scheduling through `run-parts`.

The `run-parts` command executes every executable file in a directory. System directories such as `/etc/cron.hourly/` are driven this way. Files in those directories must not contain dots in their names, because `run-parts` ignores them by default.

Testing a cron environment from an interactive shell is possible with `env -i HOME="$HOME" PATH=/usr/bin:/bin /bin/bash script.sh`. This clears inherited variables and approximates what cron provides, revealing hidden dependencies on shell setup.

## 7. Common mistakes

Assuming interactive environment variables are available under cron. They are not. Set them in the script.

Using relative paths. Cron's working directory is the user's home, not the script directory.

Relying on `/bin/sh` supporting Bash syntax. Give the script a Bash shebang and invoke it by path.

Forgetting to redirect output. Cron mails it or loses it. Always log explicitly.

Using an unescaped percent sign in a crontab command. Move format strings into the script.

Allowing overlapping runs. Use `flock` when a job can outlast its interval.

Placing secrets in crontab entries. Use a protected file instead.

## 8. Debugging cron jobs

A job that works at the terminal but fails under cron is almost always an environment problem. Work through these steps in order.

First, reproduce the minimal environment. The command below clears inherited variables and starts a fresh Bash with the PATH cron typically provides:

```bash
env -i HOME="$HOME" PATH=/usr/bin:/bin SHELL=/bin/bash \
  /bin/bash -c '/usr/local/bin/cron_audit.sh'
```

If this fails, the script depends on something from your interactive environment. Common culprits are aliases, functions defined in `.bashrc`, relative paths, and commands outside `/usr/bin` and `/bin`.

Second, inspect the schedule. Use `crontab -l` and check the five fields carefully. A schedule set to the wrong minute or a day-of-week mismatch is a frequent cause of "it never ran". Remember that cron uses the system's local timezone.

Third, check that the daemon is running. On a systemd host, `systemctl status cron` or `systemctl status crond` shows the service state. If it is stopped, no jobs run.

Fourth, inspect execution logs. `journalctl -u cron -n 50` or `grep CRON /var/log/syslog` shows when jobs started. If there is no entry at the scheduled time, the problem is in the schedule or the daemon, not the script.

Fifth, capture all output. A job line ending in `>> /var/tmp/job.stdout 2>&1` records both streams. Without this, output is mailed or lost. Check the captured file for error messages such as "command not found".

Sixth, verify permissions. The script must be executable by the account that runs it, and every parent directory in its path must be searchable by that account. A script in `/root` cannot be run by a normal user.

Finally, check for overlap. If a job is scheduled every minute but takes two minutes, `flock` prevents two instances as shown in section 5. Look at the lock warning in the log file.

### A minimal test job

To confirm cron works at all, add a harmless job that writes the time every minute:

```text
* * * * * /bin/date -u '+\%Y-\%m-\%dT\%H:\%M:\%SZ' >> /var/tmp/cron_test.log 2>&1
```

The percent signs are escaped because a bare percent sign is special in a crontab. After two minutes, `cat /var/tmp/cron_test.log` should show two timestamps. If the file stays empty, work through the checklist above in order rather than changing several things at once. Remove this test line during cleanup, and delete the log file so no scheduled artefact remains on the lab host.

## References

- [`crontab(5)` man page](https://man7.org/linux/man-pages/man5/crontab.5.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`crontab(1)` man page](https://man7.org/linux/man-pages/man1/crontab.1.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`cron(8)` man page](https://man7.org/linux/man-pages/man8/cron.8.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`flock(1)` man page](https://man7.org/linux/man-pages/man1/flock.1.html) - util-linux project, current. Accessed 2026-11-25.
- [systemd.timer man page](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html) - systemd project, current. Accessed 2026-11-25.
- [MITRE ATT&CK, "Scheduled Task/Job: Cron"](https://attack.mitre.org/techniques/T1053/003/) - The MITRE Corporation, current. Accessed 2026-11-25.
- [Ubuntu Server Documentation, "Scheduled Tasks"](https://documentation.ubuntu.com/server/how-to/software/scheduled-tasks/) - Canonical, 2024. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2164: Use cd ... || exit"](https://www.shellcheck.net/wiki/SC2164) - ShellCheck contributors, current. Accessed 2026-11-25.
