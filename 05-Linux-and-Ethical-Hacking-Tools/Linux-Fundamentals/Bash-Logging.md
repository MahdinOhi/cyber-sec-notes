---
title: Bash Logging
aliases:
  - Shell Script Logging
  - Syslog from Bash
tags:
  - bash
  - scripting
  - logging
  - syslog
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Logging

> [!info]+ Key idea
> Logging turns a script's actions into a durable record. A good logger uses consistent levels and timestamps, writes to a controlled destination, quotes untrusted data, and rotates files so they cannot grow without bound.

## 1. Fundamentals: why scripts need logs

A script that prints to the terminal loses its output when the terminal closes. A scheduled job has no terminal at all. Logging writes events to a file or to the system logging service so that results survive, can be searched later, and can be correlated with other events.

Logs serve four purposes in security work. They provide an audit trail of what automation did. They record failures that would otherwise disappear. They supply evidence during an incident. They feed monitoring systems that alert on patterns.

A log entry normally contains a timestamp, a severity level, an identifier for the source, and a message:

```text
2026-11-25T11:52:03Z INFO integrity_check baseline created for /home/labuser
```

Consistency matters more than elegance. A fixed format can be parsed by `grep`, `awk`, or a log management platform. An inconsistent format becomes unusable when you need it most.

## 2. Logging levels

Levels express severity so consumers can filter. A common set, borrowed from syslog, is:

| Level | Number | Meaning |
|---|---|---|
| debug | 7 | Detailed development information |
| info | 6 | Normal operation |
| notice | 5 | Unusual but expected event |
| warning | 4 | Something may be wrong |
| error | 3 | Operation failed |
| critical | 2 | Serious failure |
| alert | 1 | Immediate action needed |
| emergency | 0 | System unusable |

A script usually needs only debug, info, warning, and error. Define a minimum level and suppress messages below it:

```bash
LOG_LEVEL=6
log() {
    local level="$1"
    shift
    local priority
    case "$level" in
        debug) priority=7 ;;
        info)  priority=6 ;;
        warn)  priority=4 ;;
        error) priority=3 ;;
        *)     priority=6 ;;
    esac
    if (( priority <= LOG_LEVEL )); then
        printf '%s %-5s %s\n' "$(date -u '+%Y-%m-%dT%H:%M:%SZ')" \
            "$level" "$*" >> "$LOG_FILE"
    fi
}
```

The numeric comparison is inverted relative to severity: a larger number is less severe. `LOG_LEVEL=6` allows info, warning, and error but suppresses debug. Timestamps use UTC with the `Z` suffix, which avoids ambiguity across time zones.

## 3. Destinations: files and syslog

A log file is simple and portable. Use a path in a directory the script owns, create it with mode `600`, and append with `>>`. Appending is important because truncating destroys previous evidence.

The system logging service, called syslog, centralises logs from many programs. On modern Linux distributions the implementation is usually systemd-journald, with rsyslog often layered on top. The `logger` command submits a message to the logging service:

```bash
logger -p local0.info -t audit-script -- "baseline created"
```

The `-p` flag sets the facility and priority, such as `local0.info`. A facility is a category used for routing; `local0` through `local7` are reserved for local applications. The `-t` flag sets a tag that identifies the source. The `--` marks the end of options so a message beginning with a dash is safe. Messages can then be queried with `journalctl -t audit-script` or read from `/var/log/syslog` where rsyslog writes it.

Syslog has advantages: the service handles rotation, timestamps, and forwarding to a central server. A script that logs to syslog does not need to manage file permissions or rotation. For a lab script, a local file is easier to inspect; for a production script, syslog is usually preferred.

## 4. Technical internals: atomic appends and rotation

A single `printf ... >> file` is usually safe because the append mode writes at the end in one operation for small lines. However, when several processes write to the same file, lines can interleave. Use `flock` to serialise writers:

```bash
exec 9>> "$LOG_FILE"
flock 9
printf '%s\n' "$entry" >&9
flock -u 9
```

Descriptor 9 is opened in append mode, locked, written, and unlocked. The lock is released automatically when the script exits. Locking is covered in [[Bash-File-Handling]].

Log rotation renames the current log and starts a new one, keeping a bounded number of older copies. The `logrotate` service typically handles this for system logs. A script that writes its own file should either integrate with logrotate by placing a configuration file in `/etc/logrotate.d/` or implement simple rotation:

```bash
if (( $(stat -c %s "$LOG_FILE") > MAX_BYTES )); then
    mv -f -- "$LOG_FILE" "${LOG_FILE}.1"
    : > "$LOG_FILE"
fi
```

The colon command `: > file` truncates a file without producing output. Rotation must happen before a write, not during, and should use a lock to avoid races.

Timestamps should be generated at the moment of logging, not reused from a script start time. The `date -u '+%Y-%m-%dT%H:%M:%SZ'` form produces an ISO 8601 UTC timestamp that sorts chronologically as text and is unambiguous.

## 5. Security analysis

Logs often contain sensitive data. A failed login log includes usernames and IP addresses; a script log may include file paths that reveal directory structure. Set mode `600` on log files and restrict access to the owning account. Do not log passwords, tokens, or full command lines that may contain them. Trace output from `set -x` can leak secrets, as noted in [[Bash-Variables]].

Log injection is a real risk. If a message contains attacker-controlled text with embedded newlines, it can create fake log entries. Escape or encode untrusted values before writing. `printf '%q'` produces a shell-quoted form with control characters escaped, which is safe for diagnostic logs. For structured logs, replace newlines and carriage returns:

```bash
safe="${unsafe//$'\n'/ }"
safe="${safe//$'\r'/ }"
```

The `${var//pattern/replacement}` operator replaces all matches, described in [[Bash-Variables]].

Another risk is log tampering. If an attacker can write to the log file, they can remove evidence of their activity. Store logs in a directory not writable by the application account, or forward them to a remote collector. On a lab host, a root-owned directory is sufficient.

Denial of service is possible when a script logs unboundedly. An attacker who can trigger many log events can fill the disk. Rotation and rate limiting address this.

> [!warning]+ Authorized lab only
> The logging script below writes to a file under `/var/tmp` on the local host. Run it only on a system you own or are authorized to audit. Do not log real credentials or data from systems you do not control.

## 6. Practical: a reusable logging script

This script defines a small logging library and demonstrates it with a file integrity baseline. It is complete and runnable, and it can be sourced by other scripts because of the main guard.

```bash
#!/usr/bin/env bash
# audit_logger.sh - reusable leveled logger with file and syslog output
# Version 1.0 - 2026-11-25
# Usage: ./audit_logger.sh [logfile]
# Run only on systems you are authorized to audit.

set -euo pipefail
umask 077

LOG_FILE="${1:-/var/tmp/audit_script.log}"
LOG_LEVEL=6

init_log() {
    install -m 600 /dev/null "$LOG_FILE" 2>/dev/null || true
    [[ -w "$LOG_FILE" ]] || { printf 'cannot write log\n' >&2; exit 3; }
}

log_line() {
    local level="$1"
    shift
    local priority timestamp safe
    case "$level" in
        DEBUG) priority=7 ;;
        INFO)  priority=6 ;;
        WARN)  priority=4 ;;
        ERROR) priority=3 ;;
        *)     priority=6 ;;
    esac
    (( priority <= LOG_LEVEL )) || return 0
    timestamp="$(date -u '+%Y-%m-%dT%H:%M:%SZ')"
    safe="$*"
    safe="${safe//$'\n'/ }"
    safe="${safe//$'\r'/ }"
    printf '%s %-5s %s\n' "$timestamp" "$level" "$safe" >> "$LOG_FILE"
}

log_debug() { log_line DEBUG "$@"; }
log_info()  { log_line INFO  "$@"; }
log_warn()  { log_line WARN  "$@"; }
log_error() { log_line ERROR "$@"; }

log_syslog() {
    local level="$1"
    shift
    logger -p "local0.$level" -t audit-script -- "$*"
}

main() {
    init_log
    log_info "audit logger started"
    log_debug "debug messages are suppressed at level $LOG_LEVEL"
    if [[ -r /etc/passwd ]]; then
        local count
        count="$(awk -F: 'END {print NR}' /etc/passwd)"
        log_info "account database contains $count lines"
    else
        log_error "account database unreadable"
    fi
    log_warn "this is a lab demonstration only"
    log_syslog info "audit logger completed"
    log_info "audit logger finished"
    printf 'Log written to %s\n' "$LOG_FILE" >&2
}

if [[ "${BASH_SOURCE[0]}" == "$0" ]]; then
    main "$@"
    exit 0
fi
```

### 6.1 Line-by-line explanation

Line 7 enables strict mode and line 8 sets umask 077 so the log file is owner-only.

Line 10 sets the log path from the first argument or a default. Line 11 sets the minimum level to 6, allowing info, warning, and error but not debug.

Lines 13 to 16 define `init_log`. `install -m 600 /dev/null "$LOG_FILE"` creates the file with exact permissions if it does not exist, without changing an existing file's mode. The `2>/dev/null || true` combination suppresses an error when the file already exists; this is a classified, expected failure. The subsequent writability check is a guard clause that exits with status 3.

Lines 18 to 32 define `log_line`. It maps a level name to a numeric priority, returns immediately if the priority is below the configured level, generates a UTC timestamp, strips newlines and carriage returns from the message to prevent log injection, and appends a formatted line. The `(( priority <= LOG_LEVEL )) || return 0` form is a guard that works even under strict mode.

Lines 34 to 37 define thin wrappers for each level, so callers write `log_info "..."` rather than passing a level manually.

Lines 39 to 42 define `log_syslog`, which sends a message to the system logging service with facility `local0` and the given priority.

Lines 44 to 59 define `main`. It initialises the log, writes an info line, demonstrates a suppressed debug line, counts accounts with `awk` and logs the result, writes a warning, sends one syslog message, and logs completion. Line 58 prints the log path to stderr.

Lines 61 to 64 are the main guard, allowing the file to be sourced as a logging library.

### 6.2 Illustrative output

This output is illustrative from a lab VM.

```text
$ cat /var/tmp/audit_script.log
2026-11-25T11:52:03Z INFO  audit logger started
2026-11-25T11:52:03Z INFO  account database contains 42 lines
2026-11-25T11:52:03Z WARN  this is a lab demonstration only
2026-11-25T11:52:03Z INFO  audit logger finished
```

The debug line is absent because the configured level suppresses it. A syslog entry can be viewed with `journalctl -t audit-script -n 5` on a systemd host.

### 6.3 Detection and remediation

Logs are used for detection: a sudden increase in ERROR lines from an automation script indicates a failing check. To alert on it, a cron job can grep for `ERROR` and send mail, as described in [[Cron-Jobs]]. Remediation starts with reading the log entry's timestamp and message, then reproducing the failing step with tracing, covered in [[Bash-Debugging]].

## 7. Advanced practice

Structured logging makes machine parsing easy. A simple key-value format is sufficient:

```bash
printf 'ts=%s level=%s event=%s detail=%q\n' "$timestamp" "$level" "$event" "$detail"
```

The `%q` format produces a shell-escaped value with no raw newlines. JSON is more expressive but requires careful escaping; use Python or `jq` if JSON output is required.

Central logging forwards messages to a remote server. On a syslog client, this is configured in the logging daemon rather than the script. The script only needs to call `logger`, and the daemon handles transport.

For long-running scripts, a heartbeat log entry at a fixed interval proves the script is alive. Implement it with a background process and `wait`, as in [[Bash-Process-Management]], or with a timestamps file updated by cron.

## 8. Common mistakes

Printing normal output to stderr and errors to stdout breaks log separation, as covered in [[Bash-IO]]. Keep error messages on stderr.

Writing unescaped untrusted text into logs enables log injection. Strip control characters first.

Logging secrets such as tokens or command lines that contain them creates a disclosure path. Log events, not credentials.

Using local time without a timezone marker makes logs ambiguous during daylight-saving transitions. Use UTC with a `Z` suffix.

Letting a log grow forever fills the disk. Use logrotate or a size check.

Appending with `>` instead of `>>` destroys previous entries every run. Always append.

## 8. Analysing the logs a script produces

A log is only useful if someone can query it. The same filters used for system logs work on script logs. Assume a file created by the logger in section 6 with lines like `2026-11-25T11:52:03Z INFO  account database contains 42 lines`.

Select all error entries:

```bash
grep ' ERROR ' /var/tmp/audit_script.log
```

Count entries by level:

```bash
awk '{print $2}' /var/tmp/audit_script.log | sort | uniq -c
```

Show entries from a specific minute:

```bash
grep '^2026-11-25T11:5' /var/tmp/audit_script.log
```

Because the timestamp is ISO 8601 UTC, lexical sorting equals chronological sorting:

```bash
sort /var/tmp/audit_script.log | tail -n 20
```

These commands are illustrative. Pipelines and field processing are explained in [[Bash-Pipes]].

A monitoring wrapper can alert on error lines:

```bash
if grep -q ' ERROR ' /var/tmp/audit_script.log; then
    printf 'script logged an error\n' >&2
    exit 1
fi
exit 0
```

Run this wrapper from cron after the main script, and a nonzero status can be routed to alerting. Cron's output handling is covered in [[Cron-Jobs]].

### Log retention

Decide how long logs are kept before writing the script. A short retention period limits disk use but removes old evidence. A common lab choice is seven daily copies managed by logrotate. A configuration file under `/etc/logrotate.d/` might contain:

```text
/var/tmp/audit_script.log {
    daily
    rotate 7
    missingok
    notifempty
    compress
    mode 0600
}
```

The directives mean: rotate daily, keep seven copies, do not fail if the file is missing, skip rotation when empty, compress old copies, and set mode 0600 on new files. The `mode 0600` directive preserves confidentiality. System-wide logrotate configuration requires root and should be applied only on an authorized lab host.

## 10. Logs in incident response

When an incident is suspected, script logs answer three questions. What ran, when did it run, and did it succeed. A timestamped sequence of INFO lines establishes the timeline. An ERROR line marks the point where automation stopped working correctly. A missing entry is itself meaningful: if a scheduled script normally logs at 02:15 and no entry appears, the job did not run, which is covered in [[Cron-Jobs]].

Preserve logs before investigating. Copy them to a controlled directory with `cp -p` so modification times are retained, and record a hash of the copy with `sha256sum` as described in [[Bash-IO]]. This creates a chain of custody for the evidence. On a lab host, this is a useful exercise; on a real system, follow the organisation's evidence handling policy.

Do not edit raw logs during an investigation. Make a copy and analyse the copy, leaving the original untouched. Search with `grep` and `awk` as shown in section 8, and keep a record of the exact commands used so another analyst can reproduce the result.

## References

- [GNU Bash Manual, "Bash Builtins"](https://www.gnu.org/software/bash/manual/bash.html#Bash-Builtins) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`logger(1)` man page](https://man7.org/linux/man-pages/man1/logger.1.html) - util-linux project, current. Accessed 2026-11-25.
- [`syslog(3)` man page](https://man7.org/linux/man-pages/man3/syslog.3.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`journalctl(1)` man page](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) - systemd project, current. Accessed 2026-11-25.
- [`logrotate(8)` man page](https://man7.org/linux/man-pages/man8/logrotate.8.html) - logrotate project, current. Accessed 2026-11-25.
- [`install(1)` man page](https://man7.org/linux/man-pages/man1/install.1.html) - GNU Coreutils, current. Accessed 2026-11-25.
- [RFC 5424, "The Syslog Protocol"](https://www.rfc-editor.org/rfc/rfc5424) - IETF, 2009. Accessed 2026-11-25.
- [OWASP, "Logging Cheat Sheet"](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) - OWASP Foundation, current. Accessed 2026-11-25.
