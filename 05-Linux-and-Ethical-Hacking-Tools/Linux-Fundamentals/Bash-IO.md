---
title: Bash IO
aliases:
  - Standard Input Output Error
  - Bash File Descriptors
tags:
  - bash
  - scripting
  - io
  - file-descriptors
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash IO

> [!info]+ Key idea
> Bash programs communicate through three streams: standard input for reading, standard output for results, and standard error for problems. Keeping results and errors separate lets scripts be piped, logged, and automated reliably.

## 1. Fundamentals: the three streams

Every process starts with three open channels called file descriptors. A file descriptor is a number that the kernel uses to refer to an open file or stream.

| Descriptor | Name | Default destination | Typical use |
|---|---|---|---|
| 0 | stdin | Keyboard | Data read by the program |
| 1 | stdout | Terminal | Normal results |
| 2 | stderr | Terminal | Errors and warnings |

Splitting output into two streams is a deliberate design choice. Results on stdout can be piped into another tool, while errors on stderr still reach the operator. A script that prints errors to stdout contaminates data that another program is trying to parse.

The `printf` built-in writes formatted output:

```bash
printf 'User %s has uid %d\n' "$name" "$uid"
```

The `%s` placeholder takes a string, `%d` a number, and `\n` is a newline. Unlike `echo`, `printf` does not interpret backslash escapes in its arguments unless they appear in the format string, and it has no ambiguous options. Use `printf` for all script output.

Reading input uses the `read` built-in:

```bash
IFS= read -r line
```

`IFS=` prevents trimming of leading and trailing whitespace; `-r` prevents backslashes from being treated as escapes. Both are required for faithful reading. `read` returns success if it read a line and failure at end of file, which is why it controls `while` loops as shown in [[Bash-Loops]].

## 2. Technical internals: descriptors, buffers, and special files

The kernel keeps a per-process table mapping descriptor numbers to open file objects. When Bash starts an external command, the child inherits copies of descriptors 0, 1, and 2. Redirection changes what a descriptor points to before the command runs; the syntax is explained in [[Bash-Redirection]].

Additional descriptors from 3 upward can be opened for a script's own use:

```bash
exec 3> report.txt
printf 'data\n' >&3
exec 3>&-
```

The `exec` builtin with a redirection applies it to the current shell, permanently for the rest of the script. `>&3` directs output to descriptor 3, and `3>&-` closes it. This is useful for keeping a log file open without reopening it on every write.

Output buffering matters when mixing streams. stdout is line-buffered when connected to a terminal but block-buffered when redirected to a file. stderr is usually unbuffered. This means that in a redirected log, error lines may appear before earlier stdout lines even though they were printed later. Scripts that need strict ordering should send both streams to the same destination and flush explicitly where possible.

Bash provides special files that behave like streams: `/dev/stdin`, `/dev/stdout`, and `/dev/stderr` are symbolic links to the process's descriptors. Writing to `/dev/stderr` is equivalent to `>&2`. A here-string (`<<< "$var"`) feeds a string as standard input; a here-document (`<<EOF`) feeds multiple lines until a delimiter. Both are forms of redirection covered in [[Bash-Redirection]].

## 3. Security analysis

The `echo` command is a source of subtle problems. Different implementations treat `-n`, `-e`, and backslash sequences differently. A variable containing `-e` can be interpreted as an option, and a variable containing `\c` can truncate output with `echo -e`. Use `printf '%s\n' "$var"` to print arbitrary data safely.

Reading untrusted input has two risks. First, without `-r`, a backslash at the end of a line causes `read` to join the next line, which can hide content in log analysis. Second, without `IFS=`, leading whitespace is stripped, which can turn an indented line into a different value. Both flags are mandatory for security-sensitive parsing.

Binary data must not be read into shell variables. Shell variables cannot contain the NUL byte, so reading binary content truncates at the first NUL. Tools that handle binary data, such as `sha256sum`, should work with files directly rather than through shell variables. The integrity script below follows this rule.

Another risk is interleaved output in parallel scripts. If two background processes write to the same file, lines can be interleaved or overwritten. Use separate files per process and merge them after completion, or use `flock` to lock the file. Process management is covered in [[Bash-Process-Management]].

> [!warning]+ Authorized lab only
> The integrity script below reads files and writes a baseline in a directory you choose. Run it on a lab host or a system you are authorized to audit. Store the baseline on read-only or off-host storage in real deployments, because an attacker who can modify the baseline can hide changes.

## 4. Practical: a file integrity checking script

This script creates a SHA-256 baseline for a directory tree, then compares current hashes against that baseline. SHA-256 is a cryptographic hash function that produces a 256-bit fingerprint; changing any input bit changes the fingerprint. The script uses `sha256sum` from coreutils.

```bash
#!/usr/bin/env bash
# integrity_check.sh - create or verify a SHA-256 baseline of a directory
# Version 1.0 - 2026-11-25
# Usage: ./integrity_check.sh init DIR BASELINE
#        ./integrity_check.sh verify DIR BASELINE
# Run only on systems you are authorized to audit.

set -euo pipefail

SHA_CMD="$(command -v sha256sum)"
FIND_CMD="$(command -v find)"
SORT_CMD="$(command -v sort)"

usage() {
    printf 'Usage: %s init DIR BASELINE\n' "$0"
    printf '       %s verify DIR BASELINE\n' "$0"
}

make_baseline() {
    local dir="$1"
    local baseline="$2"
    local tmp
    tmp="$(mktemp)"

    while IFS= read -r -d '' file; do
        [[ -f "$file" ]] || continue
        "$SHA_CMD" "$file"
    done < <("$FIND_CMD" "$dir" -xdev -type f -print0) \
        | "$SORT_CMD" -k2 > "$tmp"

    mv -f -- "$tmp" "$baseline"
    printf 'Baseline written: %s\n' "$baseline" >&2
}

verify_baseline() {
    local dir="$1"
    local baseline="$2"
    local tmp current
    tmp="$(mktemp)"
    current="$(mktemp)"

    "$SORT_CMD" -k2 "$baseline" > "$current"

    while IFS= read -r -d '' file; do
        [[ -f "$file" ]] || continue
        "$SHA_CMD" "$file"
    done < <("$FIND_CMD" "$dir" -xdev -type f -print0) \
        | "$SORT_CMD" -k2 > "$tmp"

    if diff -u "$current" "$tmp"; then
        printf 'Result: no changes detected\n' >&2
    else
        printf 'Result: changes detected\n' >&2
        return 1
    fi

    rm -f -- "$tmp" "$current"
}

main() {
    if [[ $# -ne 3 ]]; then
        usage >&2
        exit 2
    fi
    local action="$1"
    local dir="$2"
    local baseline="$3"

    if [[ ! -d "$dir" ]]; then
        printf 'Error: not a directory: %s\n' "$dir" >&2
        exit 3
    fi

    case "$action" in
        init)
            make_baseline "$dir" "$baseline"
            ;;
        verify)
            if [[ ! -f "$baseline" ]]; then
                printf 'Error: baseline missing: %s\n' "$baseline" >&2
                exit 4
            fi
            verify_baseline "$dir" "$baseline"
            ;;
        *)
            usage >&2
            exit 2
            ;;
    esac
}

main "$@"
exit 0
```

### 4.1 Line-by-line explanation

Line 7 enables strict mode. Lines 9 to 11 resolve `sha256sum`, `find`, and `sort` to absolute paths.

Lines 13 to 16 define `usage`, printing the two accepted forms.

Lines 18 to 32 define `make_baseline`. Line 21 creates a temporary file with `mktemp`, which generates a unique name in `/tmp` and avoids race conditions. Lines 23 to 27 walk the target directory with `find -print0`, read each path with NUL delimiter, and hash regular files with `sha256sum`. The pipeline sorts by the second field (the filename) so the baseline has a stable order. The sorted output goes to the temporary file. Line 29 moves the temporary file to the baseline path with `mv -f --`; `--` prevents a baseline name beginning with a dash being treated as an option. Line 30 prints confirmation to stderr.

Lines 34 to 55 define `verify_baseline`. Lines 37 and 38 create two temporary files. Line 40 sorts the stored baseline to match current output order. Lines 42 to 46 produce the current hashes the same way as `init`. Line 48 uses `diff -u` to compare: its status is zero when files are identical. Because the `if diff ...; then` form tests status directly, strict mode does not abort on a difference. Line 52 returns status 1 when changes are found. Lines 54 and 55 remove the temporary files only on the success path; an early `return 1` leaves them behind. This is a known imperfection that the trap-based cleanup in [[Bash-Signal-Handling]] fixes.

Lines 57 to 81 define `main`. It requires exactly three arguments, validates that the directory exists, and dispatches on the action. The verify branch also checks that the baseline file exists. Lines 83 and 84 call `main` and exit.

### 4.2 Illustrative output

The following is illustrative output from a lab VM. Hashes are shortened for display.

```text
Baseline written: /var/tmp/lab_baseline.sha256

$ ./integrity_check.sh verify /home/labuser/docs /var/tmp/lab_baseline.sha256
--- /var/tmp/lab_baseline.sha256
+++ /tmp/tmp.A1b2C3
@@ -1,2 +1,2 @@
-9f86d081...  /home/labuser/docs/notes.txt
+3a7b9c12...  /home/labuser/docs/notes.txt
 5e2f1a90...  /home/labuser/docs/readme.md
Result: changes detected
```

### 4.3 Detection, remediation, and limitations

Detection is the `diff` output, which shows exactly which file changed. Remediation in a lab is to inspect the file, restore the approved version from a snapshot, and investigate how the change occurred.

The script has clear limits. It detects content changes but not permission changes, which require `stat` comparison as in [[Bash-Conditionals]]. It follows no symbolic links because `-type f` excludes them. It stores the baseline next to arbitrary user-controlled paths, so in a real deployment the baseline must be kept off-host or on read-only media. An attacker who can write both the files and the baseline can recompute a clean baseline and hide the intrusion.

## 5. Advanced practice

For a tamper-evident baseline, sign it with GPG and verify the signature before comparing hashes. This requires a private key stored offline and is beyond the scope of a lab script, but it addresses the limitation above.

The `tee` command writes to a file and to standard output at the same time, which is useful when you want both a report on screen and a saved copy:

```bash
"$SORT_CMD" -k2 "$baseline" | tee -a audit.log
```

The `-a` flag appends instead of overwriting. `tee` is covered further in [[Bash-Pipes]].

For reading a stream without a subshell, process substitution keeps counters in the parent shell, as described in [[Bash-Loops]]. For sending output of one function into another, pipelines require the producers to run in subshells; use temporary files when state must survive.

## 6. Common mistakes

Using `echo` to print variables that may start with a dash or contain backslashes produces inconsistent results. Use `printf`.

Reading a line with `read line` instead of `IFS= read -r line` mangles whitespace and backslashes.

Storing command output that may contain NUL bytes in a variable silently truncates it. Let tools work on files directly.

Printing normal results to stderr and errors to stdout, or mixing both, breaks pipelines and log parsers. Keep the convention consistent.

Leaving temporary files behind on failure, as this script does on the verify failure path, clutters `/tmp` and may leak data. Use `trap` for cleanup, taught in [[Bash-Signal-Handling]].

## 7. Reading and writing files: worked patterns

Three patterns cover most file input and output in audit scripts. Each avoids a common failure mode.

The first pattern is reading a configuration file into variables. A line with `key=value` is split at the equals sign:

```bash
while IFS= read -r line || [[ -n "$line" ]]; do
    [[ -z "$line" || "$line" == \#* ]] && continue
    key="${line%%=*}"
    value="${line#*=}"
    printf 'key=%s value=%s\n' "$key" "$value"
done < config.ini
```

The condition `|| [[ -n "$line" ]]` processes a final line that has no trailing newline. Lines that are empty or begin with `#` are skipped. `${line%%=*}` removes everything from the first equals sign onward, leaving the key; `${line#*=}` removes everything through the first equals sign, leaving the value. Values containing additional equals signs are preserved. Parameter expansion is covered in [[Bash-Variables]].

The second pattern is processing a file without loading it into memory. This is the standard line-by-line loop:

```bash
count=0
while IFS= read -r line || [[ -n "$line" ]]; do
    [[ "$line" == *ERROR* ]] && count=$((count + 1))
done < app.log
printf 'error lines: %d\n' "$count"
```

Using redirection rather than a pipe keeps the counter in the current shell, as taught in [[Bash-Loops]]. For very large files, this is much faster than `grep | wc -l` because no extra processes are created.

The third pattern is writing a report safely. Write to a temporary file, then move it:

```bash
tmp="$(mktemp /var/tmp/report.XXXXXX)"
trap 'rm -f -- "$tmp"' EXIT
{
    printf 'report header\n'
    printf 'generated: %s\n' "$(date -u '+%Y-%m-%dT%H:%M:%SZ')"
} > "$tmp"
mv -f -- "$tmp" /var/tmp/report.txt
```

The grouped redirection sends all lines to the same temporary file. The trap removes it if the script exits before the move. The move is atomic because both paths are in `/var/tmp`, so a reader never sees a partial report.

### Illustrative output

Given a file `config.ini` containing:

```text
# lab configuration
threshold=5
target=192.168.56.10
```

the first pattern produces:

```text
key=threshold value=5
key=target value=192.168.56.10
```

This output is illustrative. The comment line is skipped and the blank line produces no output.

### Common errors

A file without a final newline loses its last line in a plain `while read` loop. The `|| [[ -n "$line" ]]` form fixes this.

Reading a line with `read line` instead of `IFS= read -r line` strips indentation and interprets backslashes, which changes the data.

Writing directly to the final report path leaves a partial file on failure. Use the temporary-file pattern.

## 9. File descriptor conventions

Descriptor 9 is commonly used for lock files, as shown in [[Bash-File-Handling]], and descriptor 5 for trace output, as shown in [[Bash-Debugging]]. These choices are conventions rather than rules; Bash does not assign special meaning to numbers above 2.

When using custom descriptors, follow three habits. Open them with an explicit mode (`3<` for reading, `3>` for writing, `3>>` for appending). Close them with `3<&-` or `3>&-` before the script ends, or rely on the kernel closing them when the process exits. Document their purpose in a comment, because a reader seeing `printf ... >&9` has no other way to know what descriptor 9 represents.

A descriptor opened with `exec` stays open for the rest of the script and is inherited by child processes. This can be useful for a log stream shared by several functions, but it can also leak an open file into a background job. Close descriptors before starting a long-running child if the child does not need them.

The special path `/dev/fd/N` refers to descriptor N of the current process. Process substitution often uses this mechanism internally. You can inspect it on a Linux host with `ls -l /dev/fd`, which shows the descriptors of the `ls` process itself. This output is illustrative and varies by shell and command.

## References

- [GNU Bash Manual, "Redirections"](https://www.gnu.org/software/bash/manual/bash.html#Redirections) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "Bash Builtins"](https://www.gnu.org/software/bash/manual/bash.html#Bash-Builtins) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`sha256sum(1)` man page](https://man7.org/linux/man-pages/man1/sha256sum.1.html) - GNU Coreutils, current. Accessed 2026-11-25.
- [`mktemp(1)` man page](https://man7.org/linux/man-pages/man1/mktemp.1.html) - GNU Coreutils, current. Accessed 2026-11-25.
- [`diff(1)` man page](https://man7.org/linux/man-pages/man1/diff.1.html) - GNU Diffutils, current. Accessed 2026-11-25.
- [NIST FIPS 180-4, "Secure Hash Standard"](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) - National Institute of Standards and Technology, 2015. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC3037: Use printf instead of echo -e"](https://www.shellcheck.net/wiki/SC3037) - ShellCheck contributors, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: I/O Redirection"](https://tldp.org/LDP/abs/html/io-redirection.html) - Mendel Cooper, current. Accessed 2026-11-25.
