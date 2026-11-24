---
title: Bash Redirection
aliases:
  - Shell Redirection Operators
  - Here Documents
tags:
  - bash
  - scripting
  - redirection
  - file-descriptors
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Redirection

> [!info]+ Key idea
> Redirection changes where a command reads from and writes to by reassigning file descriptors before the command runs. Mastering the small set of operators gives precise control over reports, logs, errors, and process substitution.

## 1. Fundamentals: changing a command's streams

Redirection is the syntax that connects a command's input or output to a file or another descriptor. The most common forms are:

```bash
printf 'hello\n' > output.txt      # stdout to file, replacing content
printf 'world\n' >> output.txt     # stdout to file, appending
command < input.txt                # stdin from file
command 2> errors.log              # stderr to file
command &> all.log                 # stdout and stderr to one file
```

The `>` operator writes to a file and truncates it if it exists. `>>` appends. `<` reads from a file. `2>` redirects descriptor 2, which is standard error. `&>` redirects both stdout and stderr; the portable equivalent is `> file 2>&1`.

Order matters. In `command > file 2>&1`, Bash first points stdout at `file`, then points stderr at wherever stdout now points, so both go to the file. Reversing the order, `command 2>&1 > file`, sends stderr to the terminal's original stdout and then redirects only stdout to the file. This is a classic source of confusion.

The `>&2` operator means "send to standard error". It is used for error messages:

```bash
printf 'Error: invalid input\n' >&2
```

The `2>&1` form in a pipeline sends stderr into the pipe so a downstream stage can process it. Streams are introduced in [[Bash-IO]].

## 2. Technical internals: what Bash does before running a command

Bash processes redirections before executing the command. It parses the redirect operators, opens the specified files, and duplicates descriptors using the `dup2` system call. If any redirection fails, the command is not executed and its status is non-zero. Under strict mode, a failed redirection can stop the script.

For `> file`, Bash opens the file with write access, creating it if needed, and truncates it. For `>> file`, it opens in append mode. For `< file`, it opens for reading. A failure such as "permission denied" or "no such file or directory" is reported by Bash before the command starts.

Redirections apply to a single command by default. To apply them to a group of commands, use braces:

```bash
{
    printf 'line one\n'
    printf 'line two\n'
} > report.txt
```

The braces create a group executed in the current shell. All output from the group goes to the file. A redirection on a group is used in [[Bash-Script-Structure]] to write an entire report at once.

A subshell group using parentheses behaves similarly but runs in a child process:

```bash
(
    cd /tmp
    ls
) > listing.txt
```

The `cd` inside the subshell does not affect the parent shell. Subshells are explained in [[Bash-Loops]].

The `exec` builtin with a redirection applies it to the current shell permanently:

```bash
exec > audit.log 2>&1
```

After this line, every subsequent command writes both streams to `audit.log`. This is useful for wrapping a whole script in a log, but it makes debugging harder because nothing appears on the terminal.

## 3. Here documents and here strings

A here document feeds multiple lines to a command from the script itself:

```bash
cat <<EOF > config.ini
[audit]
enabled=true
level=strict
EOF
```

Bash reads lines until it sees the delimiter `EOF` on a line by itself. The delimiter must start at column one unless `<<-` is used, which allows leading tabs. Quoting the delimiter, as in `<<'EOF'`, prevents variable expansion inside the body, which is essential when writing literal configuration containing dollar signs.

A here string is a single-line equivalent:

```bash
read -r first second <<< "$line"
```

The `<<<` operator feeds the string plus a newline to standard input. It is commonly used with `read` to split a variable into fields without a pipeline, avoiding the subshell problem. Here strings are also used in [[Bash-Exit-Status]] for line parsing.

> [!tip]+ Choosing between here forms
> Use a here document for multi-line configuration or templates. Use a here string for a single variable. Use `< file` for real files. Avoid `echo "$var" | command` when `command <<< "$var"` keeps data in the current shell.

## 4. Process substitution

Process substitution makes the output of a command appear as a file path:

```bash
while IFS= read -r line; do
    printf 'line: %s\n' "$line"
done < <(grep 'error' app.log)
```

Bash creates a named pipe or uses `/dev/fd` to represent the command's output. The loop reads from that path. Because the loop is not a pipeline stage, it runs in the current shell and counters survive. This pattern is used in [[Bash-Loops]], [[Bash-Conditionals]], and [[Bash-IO]].

Output process substitution sends data into a command:

```bash
diff <(sort old.txt) <(sort new.txt)
```

Each `<(...)` produces a path that `diff` opens as a file. This compares sorted versions without writing temporary files. It is a concise way to compare generated data.

Process substitution is a Bash extension and does not work in POSIX `sh`. It also relies on the kernel supporting `/dev/fd` or named pipes, which is true on Linux. Under strict mode, a failure inside a process substitution is not always propagated to the parent script, because the command runs in a child. Critical data gathering should still be checked explicitly.

## 5. Security analysis

Redirection creates files, and file creation is a security operation. Writing with `>` to a predictable path in a shared directory can overwrite another user's file. Use `mktemp` for temporary output and atomic rename for final output, as taught in [[Bash-File-Handling]].

Appending to a log file with `>>` is generally safer than truncating, but an attacker who can create a symbolic link at the log path can redirect the append to a sensitive file. Keep logs in directories writable only by the script's owner.

Here documents that expand variables can leak secrets into process listings or logs if the body contains sensitive values. Prefer quoted delimiters when writing configuration that must remain literal, and set a restrictive umask for generated files.

Redirection of stderr with `2>/dev/null` hides errors. This is acceptable when failures are expected and harmless, such as searching directories that may be unreadable, but it must never be used to silence a command whose failure matters. Silent failures become false audit results.

> [!warning]+ Authorized lab only
> The examples below operate on local files in a lab directory. Run them on a host you own or are authorized to audit. Do not redirect output into system files on a production machine.

## 6. Practical: a self-contained report generator

This script uses grouped redirection, a here document, a here string, and process substitution to produce a small configuration report. It is complete and runnable.

```bash
#!/usr/bin/env bash
# redirection_demo.sh - build a report using several redirection forms
# Version 1.0 - 2026-11-25
# Usage: ./redirection_demo.sh [output_file]
# Run only on systems you are authorized to audit.

set -euo pipefail
umask 077

OUTPUT="${1:-/var/tmp/redirection_report.txt}"
TMP="$(mktemp /var/tmp/report.XXXXXX)"
trap 'rm -f -- "$TMP"' EXIT

write_header() {
    local target="$1"
    cat > "$target" <<EOF
=== Lab audit configuration ===
Generated: $(date '+%Y-%m-%d %H:%M:%S %Z')
Host: $(hostname)
EOF
}

append_shell_info() {
    local target="$2"
    local shell_name
    IFS=: read -r _ _ _ _ _ shell_name _ <<< "$1"
    {
        printf 'Login shell: %s\n' "$shell_name"
        printf 'Note: this value came from a here string\n'
    } >> "$target"
}

append_account_list() {
    local target="$1"
    printf '\nAccounts with UID >= 1000:\n' >> "$target"
    while IFS= read -r line; do
        printf '  %s\n' "$line"
    done < <(awk -F: '$3 >= 1000 {print $1}' /etc/passwd) >> "$target"
}

main() {
    local first_account
    first_account="$(awk -F: 'NR==1 {print $0}' /etc/passwd)"

    write_header "$TMP"
    append_shell_info "$first_account" "$TMP"
    append_account_list "$TMP"

    mv -f -- "$TMP" "$OUTPUT"
    printf 'Report saved to %s\n' "$OUTPUT" >&2
}

main "$@"
exit 0
```

### 6.1 Line-by-line explanation

Line 7 enables strict mode and line 8 sets a restrictive umask.

Line 10 sets the output path. Lines 11 and 12 create a unique temporary file and register an EXIT trap to remove it. The trap uses single quotes so `$TMP` is expanded when the trap fires.

Lines 14 to 21 define `write_header`. The unquoted here document delimiter `EOF` allows expansion of `date` and `hostname`, so the report contains live values. The redirection `> "$target"` attaches the whole here document to the target file.

Lines 23 to 31 define `append_shell_info`. It takes a passwd line as the first argument and a target path as the second. Line 26 uses a here string with `IFS=: read -r` to split the passwd line into fields, keeping only the shell in field 7. Lines 27 to 30 group two `printf` commands and append them with `>> "$target"`.

Lines 33 to 40 define `append_account_list`. It appends a heading, then reads accounts from a process substitution of `awk`. The loop body prints each account, and the redirection on the `done` line applies to the whole loop. Because process substitution keeps the loop in the current shell, no state is lost.

Lines 42 to 53 define `main`. Line 44 captures the first passwd line. Lines 46 to 48 call the three report functions. Line 50 moves the temporary file atomically to the final path. Line 51 prints confirmation to stderr.

Lines 55 and 56 call `main` and exit successfully.

### 6.2 Illustrative output

This output is illustrative from a lab VM.

```text
$ cat /var/tmp/redirection_report.txt
=== Lab audit configuration ===
Generated: 2026-11-25 11:42:10 UTC
Host: seclab-01
Login shell: /bin/bash
Note: this value came from a here string

Accounts with UID >= 1000:
  alice
  labuser
```

### 6.3 Verification

Run `awk -F: '$3 >= 1000 {print $1}' /etc/passwd` directly and compare the list with the report. They should match.

## 7. Advanced practice

File descriptor manipulation supports more complex flows. To capture both streams of a command into different files:

```bash
command > out.log 2> err.log
```

To append stderr to an already-open stdout stream, use `2>&1`. To swap streams, a temporary descriptor is needed:

```bash
command 3>&1 1>&2 2>&3 3>&-
```

This is rarely used but illustrates that descriptors are simply numbers that can be duplicated.

The `exec` builtin can open a file for reading on a custom descriptor:

```bash
exec 3< data.txt
while IFS= read -r line <&3; do
    printf '%s\n' "$line"
done
exec 3<&-
```

This keeps descriptor 3 independent of stdin, which is useful when a function must read both user input and a data file.

## 8. Common mistakes

Reversing `> file 2>&1` into `2>&1 > file` sends errors to the wrong place. Read redirections left to right.

Using `>` when append was intended destroys existing log content. Use `>>` for logs.

Leaving the here document delimiter indented when using `<<` causes Bash not to recognise the end. Use `<<-` with tab indentation, or place the delimiter at column one.

Assuming a process substitution failure stops the script. It runs in a child; check critical output explicitly.

Redirecting stderr to `/dev/null` to silence a command that matters hides evidence. Only suppress errors you have classified as expected.

## 9. Redirection operator reference

The following table collects the operators used most often in scripts. Each is shown with the descriptor it affects.

| Operator | Effect |
|---|---|
| `cmd > file` | stdout to file, truncating |
| `cmd >> file` | stdout to file, appending |
| `cmd < file` | stdin from file |
| `cmd 2> file` | stderr to file |
| `cmd 2>> file` | stderr appended to file |
| `cmd > file 2>&1` | both streams to the same file |
| `cmd &> file` | both streams to the same file, Bash shorthand |
| `cmd >&2` | stdout to stderr |
| `cmd 2>&1` | stderr to stdout |
| `cmd &> /dev/null` | discard both streams |
| `cmd <<< "text"` | stdin from a here string |
| `cmd <<EOF` | stdin from a here document |
| `cmd < <(other)` | stdin from process substitution |
| `exec 3> file` | open descriptor 3 for writing in this shell |
| `exec 3>&-` | close descriptor 3 |

The order of redirections is evaluated left to right. `cmd > file 2>&1` and `cmd 2>&1 > file` are not equivalent: the first sends both streams to the file, while the second sends stderr to the terminal's stdout and then redirects stdout to the file. When in doubt, use the `&>` shorthand for combining streams.

A redirection that fails prevents the command from running. For example, `printf 'x' > /root/protected.txt` as an unprivileged user produces a permission error and does not execute the `printf`. Under strict mode, this failure stops the script. Check writability first with `[[ -w "$path" ]]` when a friendly message is preferable, as shown in [[Bash-Conditionals]].

Descriptors above 2 are useful when a script needs two inputs at once:

```bash
exec 3< accounts.txt
while IFS=: read -r name _ uid _ _ home shell <&3; do
    printf 'uid=%s shell=%s\n' "$uid" "$shell"
done
exec 3<&-
```

The account file is attached to descriptor 3, leaving standard input free for user interaction or another command. The loop reads from descriptor 3 using `<&3`, and the descriptor is closed afterward.

### Verifying redirection behaviour

Run these commands in a lab directory and inspect the files:

```bash
printf 'first\n' > test.txt
printf 'second\n' >> test.txt
printf 'problem\n' > errors.txt 2>&1
cat test.txt
cat errors.txt
```

`test.txt` contains two lines because `>>` appends. `errors.txt` contains one line because `printf` produced no error. To see a real stderr redirection, use a failing command such as `grep missing nonexistent.txt 2> errors.txt`. These commands are illustrative and safe on a lab host.

## 11. Common redirection mistakes

Truncating by accident is the most destructive mistake. The `>` operator replaces a file's contents immediately, before the command runs. If the command then fails, the original content is gone. When updating an important file, write to a temporary file and move it, as taught in [[Bash-File-Handling]].

Redirecting into a relative path depends on the working directory. A cron job runs from the user's home directory, so `> report.txt` writes there rather than beside the script. Use absolute paths in every redirection that matters.

Combining streams in the wrong order, `2>&1 > file`, sends errors to the original stdout. Read each operator left to right and remember that each one changes the current destination.

Forgetting that a here document expands variables can expose values or produce unintended text. Use `<<'EOF'` when the body must remain literal, such as a configuration template containing dollar signs.

Finally, discarding stderr with `2>/dev/null` removes evidence. Suppress it only for failures you have classified as harmless, and add a comment saying why. A silent failure in a data-gathering command produces a misleading report, which is the central theme of [[Bash-Error-Handling]].

## References

- [GNU Bash Manual, "Redirections"](https://www.gnu.org/software/bash/manual/bash.html#Redirections) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "Here Documents"](https://www.gnu.org/software/bash/manual/bash.html#Here-Documents) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "Process Substitution"](https://www.gnu.org/software/bash/manual/bash.html#Process-Substitution) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`dup2(2)` man page](https://man7.org/linux/man-pages/man2/dup2.2.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`mktemp(1)` man page](https://man7.org/linux/man-pages/man1/mktemp.1.html) - GNU Coreutils, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2094: Make sure not to read and write the same file in the same pipeline"](https://www.shellcheck.net/wiki/SC2094) - ShellCheck contributors, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Here Documents"](https://tldp.org/LDP/abs/html/here-docs.html) - Mendel Cooper, current. Accessed 2026-11-25.
- [POSIX Shell Command Language, "Redirections"](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html#tag_18_09_01) - IEEE and The Open Group, IEEE Std 1003.1-2017, 2017. Accessed 2026-11-25.
