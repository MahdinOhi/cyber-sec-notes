---
title: Standard Error
aliases:
  - stderr
  - fd 2
tags:
  - linux
  - shell
  - file-descriptors
  - logging
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Standard Error

> [!info]+ Key idea
>
> Standard error is file descriptor 2, the channel reserved for diagnostics and error messages. Keeping it separate from standard output lets a program's results be saved or piped while warnings and failures remain visible.

## What standard error is

When a program starts, descriptor 2 is open alongside descriptors 0 and 1. By convention it carries error messages, warnings, and progress information that is not part of the program's normal results. This separation is a design choice inherited from early Unix and is one of the reasons command pipelines are reliable: a tool can send matches to standard output while reporting problems on standard error.

Because the convention is strong, most shells display both streams on the terminal by default, but redirection can send them to different places. See [[Standard-Output]] and [[File-Descriptors]].

## The system-call basis

Like standard output, standard error ultimately uses the `write` system call, number 1 on x86-64 and 64 on ARM64, with descriptor 2 as the first argument. There is no special error-writing call. The distinction is purely which descriptor the program chooses.

The C library provides `stderr`, a `FILE` stream for descriptor 2, and functions such as `fprintf(stderr, ...)` and `perror`. Standard error is normally unbuffered, so diagnostics appear immediately. This is deliberate: a program that crashes should still have written its error message.

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    fprintf(stdout, "normal result\n");
    fprintf(stderr, "diagnostic message\n");
    const char text[] = "raw error on fd 2\n";
    if (write(2, text, sizeof(text) - 1) < 0) return 1;
    return 0;
}
```

This program writes one line to standard output using `fprintf`, one to standard error using `fprintf(stderr, ...)`, and one directly to descriptor 2 using `write`. Compile with `gcc err_fd.c -o err_fd` and run it. Then try `./err_fd > /tmp/result.txt` and observe that the diagnostics remain on the terminal while the result goes to the file.

## Redirecting standard error

```bash
# Send errors to a separate file
/bin/ls /nonexistent_lab_path 2> /tmp/lab_error.txt
cat /tmp/lab_error.txt

# Discard errors while keeping output
/bin/ls /nonexistent_lab_path 2> /dev/null

# Merge errors into standard output, then pipe
grep -Ri 'lab' /tmp 2>&1 | head -n 10

# Merge in the other order and observe the difference
printf 'stdout only\n' 2>&1 > /tmp/lab_redirect.txt
cat /tmp/lab_redirect.txt

rm -f /tmp/lab_error.txt /tmp/lab_redirect.txt
```

The `2>` operator redirects descriptor 2. `2>&1` duplicates descriptor 1 onto descriptor 2, so errors travel wherever output goes. Order matters: `> file 2>&1` sends both to the file, while `2>&1 > file` sends errors to the original output destination and only normal output to the file. This distinction is a frequent source of mistakes in scripts.

## Diagnostics as a data source

Error output is not just noise. System utilities use it to report failures, and automation often parses it. A command that fails should still produce a clear diagnostic. Good programs distinguish expected results from problems so that callers can handle each appropriately.

```bash
# Check exit status separately from output
command_result=$(ls /nonexistent_lab_path 2>/dev/null); status=$?
printf 'exit status: %d\n' "$status"

# Capture both streams into one variable
combined=$(ls /nonexistent_lab_path 2>&1); printf 'captured: %s\n' "$combined"

# Count error lines in a log search
grep -c 'permission denied' /var/log/syslog 2>/dev/null || true
```

The first lines store the exit status separately from discarded errors. The second captures merged output. The final line counts matching lines in a log if the file exists. Note that exit status and error output are independent signals; a program can print errors and still exit with status zero, though that is poor practice.

## Exit status versus error stream

Every command returns an integer exit status, available in the shell as `$?`. By convention zero means success and non-zero means failure. The error stream is separate from this. A robust script checks the exit status rather than the presence of error text, because messages vary between versions and locales. Conversely, a command may write warnings to standard error while succeeding, so the presence of error output alone does not imply failure.

## Security analysis

Standard error matters in security work for several reasons. First, diagnostics often reveal version numbers, paths, usernames, and internal state that are useful to an attacker during reconnaissance. Tools that print stack traces or detailed errors to a client can leak information. Defensive practice is to log details internally and return generic messages externally.

Second, error output is a common logging channel. Services write failures to standard error, and the init system captures it into the journal. An attacker who can control error text may inject misleading log entries, so logs should be treated as untrusted and parsed carefully. Terminal escape sequences in error messages can also be dangerous when displayed, for the reasons discussed in [[Standard-Output]].

Third, redirecting errors incorrectly can hide evidence. A script that sends all diagnostics to `/dev/null` makes later investigation impossible. In an authorized lab, examine both streams when a tool fails, record the exact message, and check the exit status. Detection engineering often turns specific error strings into alerts, which makes stable, well-worded diagnostics valuable.

> [!important]+ Logging principle
>
> Preserve error output. Write it to a log file or the journal rather than discarding it. Include timestamps and context. Treat the content as untrusted when displaying or parsing it.

## Observing error streams on a live system

```bash
# See where a process's error stream points
readlink /proc/self/fd/2

# Confirm that a complete copy of every process inherits all three streams
ls -l /proc/self/fd/{0,1,2}

# List service units whose standard error goes to the journal
journalctl -u ssh --since '10 min ago' -p warning --no-pager 2>/dev/null | head -n 10
```

`readlink` on descriptor 2 shows the destination, often the same terminal as standard output. Listing descriptors 0, 1, and 2 confirms the standard trio. The `journalctl` command reads warning-level entries for the SSH unit from the last ten minutes, demonstrating where service diagnostics end up on a systemd system. These are read-only checks.

## Advanced topics

The `dup2` system call, number 33 on x86-64, is how shells implement `2>` and `2>&1` before launching a child. Programs can write structured diagnostics instead of plain text, using logging libraries that emit JSON for collection by a central system. Signal handlers should use only async-signal-safe functions; `write` to descriptor 2 is safe, while `fprintf` generally is not. The `tee` command can capture both streams to a file and the terminal simultaneously. Some tools offer a quiet mode that suppresses normal output but keeps errors, which is useful in scripts.

## Common misconceptions

A common misconception is that errors always appear on standard output; they appear on descriptor 2 unless redirected. Another is that error output means the command failed; warnings can accompany success. A third is that discarding errors with `2>/dev/null` makes a script cleaner; it usually makes debugging harder. A fourth is that `2>&1` and `> file 2>&1` are equivalent; they are not.

## Related notes

See [[Standard-Input]], [[Standard-Output]], [[File-Descriptors]], [[System-Calls]], [[systemd]], and [[Linux-Server-Environments]] for service logging.

## Diagnostic design for tools

A well-designed tool separates results from diagnostics so that automation can consume output cleanly. The convention is simple: results go to descriptor 1, and errors, warnings, and progress information that is not part of the result go to descriptor 2. A tool that prints warnings into its result stream breaks parsers. A tool that prints results to the error stream hides them when errors are redirected.

```bash
# A tool that follows the convention and one that does not can be compared
grep -i 'linux' /etc/os-release 2>/dev/null | head -n 2
ls /definitely_missing_lab_path 2>/dev/null
echo "exit status of the failed ls: $?"
```

The first command produces results on standard output. The second suppresses the error, leaving no output but a non-zero status. Checking status separately from text is the robust approach.

## Logging frameworks and levels

Applications use logging levels such as debug, info, warning, error, and critical. The level lets an operator controlverbosity without changing code. On Linux, logs written to standard error by a service are captured by the init system and placed in the journal. A program that writes structured JSON to standard error makes central collection and filtering easier.

```bash
# Show journal entries by priority for a lab service
journalctl -p err --since '1 hour ago' --no-pager 2>/dev/null | head -n 15

# Follow a unit's output in real time
journalctl -u ssh -f 2>/dev/null | head -n 5 &
journal_pid=$!
sleep 1
kill -TERM $journal_pid 2>/dev/null || true
```

`journalctl -p err` filters to errors and more severe entries. The follow example is stopped after a second so it does not run indefinitely. These are read-only observations.

## Preserving evidence during automation

Automation often redirects errors to keep logs clean, which destroys diagnostic evidence. A better pattern is to capture errors into a dedicated file with a timestamp and to check exit status explicitly. A wrapper script that records both streams and the status makes later investigation possible.

```bash
# Run a command while preserving both streams separately
{
  printf 'command: ls /definitely_missing_lab_path\n'
  printf 'time: %s\n' "$(date -Is)"
  ls /definitely_missing_lab_path > /tmp/lab_cmd_out.txt 2> /tmp/lab_cmd_err.txt
  printf 'status: %d\n' "$?"
} >> /tmp/lab_cmd_log.txt 2>&1
cat /tmp/lab_cmd_log.txt
cat /tmp/lab_cmd_err.txt
rm -f /tmp/lab_cmd_out.txt /tmp/lab_cmd_err.txt /tmp/lab_cmd_log.txt
```

The braces group the record into one log file while the command's streams go to separate files. This pattern is simple and preserves what happened.

## Security analysis continued

Error messages can leak sensitive information. A stack trace may reveal internal paths, library versions, and variable names. A database error may expose query structure. Defensive practice is to log details internally and return a generic message to an untrusted client. During an assessment, such verbose errors are valuable findings because they accelerate reconnaissance.

Error text can also be forged. An attacker who controls a value echoed into a log can insert fake lines or escape sequences. Treat logs as untrusted input when displaying or parsing them, escape control characters, and correlate with independent sources. Forwarding logs to a separate system prevents a compromised host from erasing them.

## Summary and study path

Standard error is descriptor 2, reserved for diagnostics. Keeping it separate from results enables reliable pipelines and clean automation. Preserve it, filter it deliberately, and treat its contents as untrusted when displaying or parsing. Continue with [[Standard-Input]], [[Standard-Output]], [[File-Descriptors]], and [[Linux-Server-Environments]].

## Separating streams in pipelines and scripts

A pipeline connects standard output only; standard error continues to the terminal unless redirected. This is why a scanning tool can fill a terminal with warnings while its useful results flow into the next command. Understanding which stream a message uses lets you control it precisely.

```bash
# Redirect only standard error while piping standard output
grep -Ri 'lab' /tmp 2>/tmp/lab_grep_err.txt | head -n 5
wc -l /tmp/lab_grep_err.txt 2>/dev/null || true
rm -f /tmp/lab_grep_err.txt

# Capture both streams to one file in the right order
{ ls /definitely_missing_lab_path; echo 'second command'; } > /tmp/lab_both.txt 2>&1
cat /tmp/lab_both.txt
rm -f /tmp/lab_both.txt
```

The first command keeps errors in a file while results are piped. The second merges both streams in order. The placement of `2>&1` after the redirection is what merges them correctly.

## Exit status and error reporting patterns

A common script pattern is to check status immediately after a command, before any other command changes it. Capturing status into a variable avoids losing it. A function that returns non-zero on failure lets a caller handle errors consistently. Combining status checks with clear messages makes automation debuggable.

```bash
# Capture status immediately
grep -q 'linux' /etc/os-release
status=$?
if [ "$status" -eq 0 ]; then
  echo 'found'
else
  echo "grep failed with status $status" >&2
fi

# Write a diagnostic to standard error from a script
printf 'lab warning: check the configuration\n' >&2
```

The `>&2` redirection writes to standard error. This is the standard way for a shell script to emit a diagnostic.

## Central logging and forwarding

A service writing to standard error on a systemd system has that output captured in the journal. Forwarding the journal to a remote collector protects evidence if the host is compromised. On Debian family systems, traditional files under `/var/log` are also common, and a tool such as logrotate manages their size.

```bash
# Show journal output for a unit and its priority
journalctl -u ssh -p warning --no-pager 2>/dev/null | tail -n 10

# Show log rotation configuration if present
ls /etc/logrotate.d/ 2>/dev/null | head -n 10
```

The journal query and the rotation listing are read-only. Understanding where diagnostics end up is part of both administration and investigation.

## Summary continued

Standard error is descriptor 2 and carries diagnostics. It is separate from results, typically unbuffered, and captured by the init system for services. Preserve it, redirect it deliberately, check exit status separately, and treat its contents as untrusted when displaying them. Continue with [[Standard-Input]], [[Standard-Output]], [[File-Descriptors]], and [[Linux-Server-Environments]].

## Verification checklist

Check where descriptor 2 points, confirm that a command's status is available separately from its text, and verify that service diagnostics reach the journal. Preserve error output rather than discarding it.

```bash
readlink /proc/self/fd/2
ls /definitely_missing_lab_path 2>/dev/null; echo "status: $?"
journalctl -p err --since '1 hour ago' --no-pager 2>/dev/null | head -n 10
```

A common mistake is treating error output as proof of failure; warnings can accompany success. Another is redirecting errors to `/dev/null` in a script, which removes the only diagnostic when something breaks. A third is trusting log text without escaping control characters, which an attacker can forge.

## Study path

See [[Standard-Input]], [[Standard-Output]], [[File-Descriptors]], and [[Linux-Server-Environments]] for stream handling and service logging.

## Summary and further context

Standard error is descriptor 2, the conventional channel for diagnostics. It exists so that a tool's results can be piped or saved while its warnings and failures remain visible. The kernel treats it exactly like any other descriptor; the distinction is a program convention that the shell, the init system, and log collectors all rely on.

A few habits make the convention useful in practice. Check a command's exit status separately from its error text, because messages vary between versions and locales. Preserve error output rather than sending it to `/dev/null`, since it is the primary diagnostic when something fails. Merge streams deliberately with `> file 2>&1` when you want one record, and remember that the order of redirections changes the result. For services, the init system captures descriptor 2 into the journal, so forwarding logs to an independent system protects evidence.

Errors are also a source of information during security work. Verbose diagnostics can reveal versions and internal paths, which is a finding during reconnaissance, and forged log lines are possible when an attacker controls text that gets written. Treat error text as untrusted when you display or parse it, escape control characters, and correlate it with other evidence. These practices turn a simple stream convention into a reliable diagnostic and investigative tool.

## References

- [stderr(3) — Linux manual page](https://man7.org/linux/man-pages/man3/stderr.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [write(2) — Linux manual page](https://man7.org/linux/man-pages/man2/write.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [bash(1) — Linux manual page, redirection section](https://man7.org/linux/man-pages/man1/bash.1.html) — GNU Project, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [journalctl(1) — Linux manual page](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — systemd project, current. Accessed 2026-11-25.
- [The Linux Programming Interface](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
