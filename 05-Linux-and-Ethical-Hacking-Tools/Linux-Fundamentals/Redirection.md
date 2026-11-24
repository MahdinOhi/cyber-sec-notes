---
title: Redirection in the Shell
aliases:
  - Input and Output Redirection
  - File Descriptor Redirection
tags:
  - linux
  - shell
  - file-descriptors
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Redirection in the Shell

> [!info]+ Key idea
>
> Redirection changes where a command's input and output go by duplicating file descriptors onto new destinations before the command runs. The operators `>`, `<`, `>>`, and `2>` are shell syntax that manipulate descriptors 0, 1, and 2, and their order of evaluation explains many common surprises.

## Introduction and purpose

By default, a command reads from standard input, writes normal output to standard output, and writes errors to standard error. These are three file descriptors numbered 0, 1, and 2. Redirection lets the shell connect those descriptors to files, pipes, or other descriptors instead of the terminal. It is how you save output to a file, feed a file into a command, discard unwanted errors, or send errors and output to the same place.

Redirection is not implemented by the command being run. The shell performs it in the child process between `fork` and `exec`, using system calls such as `open`, `dup2`, and `close`. The command simply reads from descriptor 0 and writes to 1 and 2, unaware of where they lead. Understanding this mechanism makes the operators predictable instead of memorised.

Redirection connects to [[Pipes]], [[Command-Execution]], [[File-Descriptors]], [[Standard-Input]], [[Standard-Output]], [[Standard-Error]], and [[Command-Substitution]]. It is used constantly in [[Shell-Scripts-Introduction]] and security tooling.

## File descriptors and duplication

A file descriptor is an integer that a process uses to refer to an open file or device. The kernel keeps a per-process table mapping descriptors to open file descriptions, which contain the file, position, and access mode. The first three descriptors have conventional meanings:

- 0: standard input
- 1: standard output
- 2: standard error

The shell uses `dup2(oldfd, newfd)` to make `newfd` refer to the same open file description as `oldfd`. For example, to redirect standard output to a file, the shell opens the file to get a descriptor, then calls `dup2(filefd, 1)`. From that point on, anything the command writes to descriptor 1 goes to the file. The original descriptor 1, which pointed to the terminal, is closed by `dup2` if it was open.

This is why the order of redirections matters. Consider:

```bash
command > file 2>&1
```

The shell processes redirections left to right. First, `> file` opens the file and duplicates it onto descriptor 1. Then `2>&1` makes descriptor 2 refer to whatever descriptor 1 currently refers to, which is the file. Both output streams go to the file.

Reversing the order:

```bash
command 2>&1 > file
```

First `2>&1` makes descriptor 2 point to the current standard output, the terminal. Then `> file` changes descriptor 1 to the file. The result is that errors still go to the terminal while normal output goes to the file. This is one of the most common redirection mistakes.

## Common redirection operators

| Operator | Effect |
|---|---|
| `command > file` | Send standard output to file, replacing contents |
| `command >> file` | Append standard output to file |
| `command < file` | Read standard input from file |
| `command 2> file` | Send standard error to file |
| `command 2>> file` | Append standard error to file |
| `command &> file` | Send both output and error to file (Bash) |
| `command > file 2>&1` | Portable way to send both to file |
| `command 2>&1 \| tee file` | Send both to tee and screen |
| `command < /dev/null` | Provide immediate end-of-file on input |
| `command > /dev/null` | Discard standard output |
| `command <<< "text"` | Here string, provide text as input (Bash) |
| `command <<EOF` | Here document, read input until delimiter |

The `&>` form is Bash-specific; for portable scripts use `> file 2>&1`. The POSIX form for both streams to a file is slightly more verbose but works everywhere.

## Practical: using redirection

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Save output to a file:

```bash
ls /etc > /tmp/etc-list.txt
```

If the file exists, its contents are replaced. To avoid accidental destruction, enable noclobber:

```bash
set -o noclobber
ls /etc > /tmp/etc-list.txt
```

This produces "cannot overwrite existing file" if it already exists. Use `>|` to force an overwrite when intended.

Append instead:

```bash
echo "new line" >> /tmp/etc-list.txt
```

Feed input from a file:

```bash
wc -l < /etc/passwd
```

Illustrative output:

```text
45
```

Unlike `wc -l /etc/passwd`, the redirection form prints only the count, not the filename, because wc reads from standard input and has no filename to display.

Discard output:

```bash
grep -R 'pattern' /etc 2>/dev/null
```

This suppresses permission errors while showing matches. Be cautious: hiding errors can conceal real problems. Prefer capturing them to a file during diagnosis.

Send both streams to one file:

```bash
grep -R 'pattern' /etc > /tmp/results.txt 2>&1
```

Here documents provide multi-line input:

```bash
cat <<EOF > /tmp/note.txt
line one
line two
EOF
```

The delimiter `EOF` is arbitrary; the shell reads until a line containing only the delimiter. With `<<-`, leading tabs are stripped, which is useful in indented scripts. Quoting the delimiter, as in `<<'EOF'`, prevents expansion inside the body.

Process substitution creates a file descriptor backed by a command:

```bash
diff <(sort file1) <(sort file2)
```

Bash creates a pipe or `/dev/fd` entry for each process substitution, so `diff` sees two filenames. This avoids temporary files and is a clean way to compare command output.

> [!warning]+ Authorized use only
>
> Practise redirection only on local lab files and authorized systems. Be careful with `>` because it silently replaces files, and never redirect output over important configuration or evidence files. Use dummy files for tests.

## Common errors and pitfalls

The noclobber behaviour mentioned above is one guard against accidental destruction. Another is to avoid redirecting to the same file you are reading from:

```bash
sort file > file
```

The shell opens the output file for writing before `sort` reads it, so the file is truncated and the data is lost. Use a different output file and then move it into place.

A related issue is that redirections are processed before the command runs. In:

```bash
> /tmp/output.txt nonexistent_command
```

The file is created even though the command fails. This is expected and sometimes useful, but it surprises learners who assume redirection happens only if the command succeeds.

Attempting to redirect to a file in a directory you cannot write produces "Permission denied". Redirecting a directory as output produces "Is a directory". Writing to a full filesystem produces "No space left on device", and the partially written file may remain.

Using `2>&1` before `> file` sends errors to the old destination, as explained above. This ordering error is extremely common.

## Security analysis

Redirection has several security implications:

- Using `>` on a sensitive file can destroy it accidentally or through a crafted filename. Protect important files with permissions and use `noclobber` in scripts.
- Redirecting errors to `/dev/null` hides evidence of failure and can conceal attacks in logs. Capture errors instead.
- Writing logs or evidence with permissive umask settings can expose them to other users. Check resulting permissions.
- Process substitution and here documents can embed secrets in script files or command lines, where they are visible to anyone who can read the script or process table.
- Symlink attacks are possible when writing to predictable paths in world-writable directories, because `>` follows symbolic links. Use private directories and atomic file creation.

Detection commands:

```bash
ls -l /tmp/results.txt
umask
grep -Rn '2>/dev/null' scripts/ 2>/dev/null
find /tmp -type l -ls 2>/dev/null
```

Reviewing resulting permissions and searching for discarded errors in scripts helps identify risky patterns. Unexpected symlinks in shared directories deserve investigation. [[Privilege-Escalation-Misconfigurations]] covers symlink and writable-path attacks in more detail.

## Advanced: descriptor manipulation and here documents

Bash allows arbitrary descriptor numbers:

```bash
exec 3> /tmp/fd3.txt
echo "written via fd 3" >&3
exec 3>&-
```

The first line opens a file and binds it to descriptor 3 in the current shell. The second writes to that descriptor. The third closes it. This is used in scripts that need to keep a log file open or redirect output for a block of commands:

```bash
{
    echo "start"
    date
    echo "end"
} > /tmp/block.log
```

The brace group runs in the current shell, but its combined output is redirected. This differs from a subshell with parentheses, which would run in a child. [[Command-Execution]] explains the distinction.

Duplicate input from a descriptor with `<&`, for example `exec 0<&3` to make standard input come from descriptor 3. The special form `exec &>file` redirects both output streams of the shell itself, which is common in daemons and scripts that want all later output captured.

Here documents deserve a closer look because expansion rules differ based on the delimiter. With an unquoted delimiter, the shell performs parameter expansion, command substitution, and arithmetic expansion on the body, and backslash-newline is treated specially. With a quoted delimiter, the body is literal. This makes here documents a convenient way to generate configuration files with variable values:

```bash
cat <<EOF > /etc/myapp.conf
user=$USER
home=$HOME
EOF
```

Here strings `<<<` are a compact form for a single line, useful with commands that read input:

```bash
base64 <<< "hello"
```

Illustrative output:

```text
aGVsbG8K
```

The trailing newline is included, which matters for exact comparisons.

## Common mistakes and misconceptions

Putting `2>&1` before `> file` does not send errors to the file; ordering matters.

Using `>` truncates the target before the command runs, so redirecting to the input file destroys it.

Assuming `&>` is portable is wrong; it is Bash-specific.

Discarding errors with `2>/dev/null` hides useful diagnostic information and potentially evidence.

Thinking the command performs the redirection is wrong; the shell does it before exec.

## Redirection with here documents in practice

Here documents are widely used to generate configuration files from scripts because they make multi-line content readable. A typical example writes a configuration block with substituted values:

```bash
cat > /etc/myapp.conf <<EOF
[server]
host=$HOSTNAME
port=8080
user=$USER
EOF
```

Illustrative resulting file:

```text
[server]
host=labvm
port=8080
user=alice
```

Because the delimiter is unquoted, the shell expands variables in the body before handing it to `cat`. If the content should be literal, quote the delimiter:

```bash
cat > /etc/myapp.conf <<'EOF'
[server]
host=$HOSTNAME
port=8080
EOF
```

The resulting file contains the literal text `$HOSTNAME`, which is what you want when writing a configuration that will be read by another program. Choosing quoted or unquoted delimiters deliberately is part of safe script writing. [[Quoting-and-Escaping]] explains the underlying rules.

A here document can also feed a command directly:

```bash
grep -E '^root' <<EOF
$(getent passwd root)
EOF
```

Here command substitution inside the body runs because the delimiter is unquoted. This is a compact way to pass generated text, but it is less readable than a pipeline and can be surprising. Prefer explicit pipelines for complex transformations.

## File descriptor recipes

A few recipes cover most redirection needs beyond the basics.

Capture output and error into separate files:

```bash
command > /tmp/out.log 2> /tmp/err.log
```

Append both to one file:

```bash
command >> /tmp/all.log 2>&1
```

Swap standard output and error, which is occasionally useful when a tool writes results to error:

```bash
command 3>&1 1>&2 2>&3
```

This uses descriptor 3 as temporary storage. The order of operations matters at every step, as explained earlier.

Run a command with no input and no output, useful for tests:

```bash
command < /dev/null > /dev/null 2>&1
```

This pattern is common in service scripts and in checks where only the exit status matters. [[Exit-Codes]] explains why status is the useful result.

## Diagnosing redirection failures

When redirection fails, the shell reports an error before the command runs. "Permission denied" means the target cannot be written or read. "No such file or directory" means a parent directory is missing. "Is a directory" means the target is a directory. "Too many open files" indicates a descriptor limit, which is relevant in long-running processes.

A useful diagnostic is to run the command with `set -x`, which shows the redirection as the shell will apply it:

```bash
set -x
echo test > /tmp/test.txt
set +x
```

Illustrative trace:

```text
+ echo test
```

Interestingly, the trace shows the command without the redirection, because Bash prints the expanded command words. The redirection still happens. To see file system effects, inspect the target with `stat`.

Another common issue is that redirection applies to the whole command, including parts that do not need it. In a pipeline, each stage has its own redirections, and `2>&1` in one stage does not affect others. Apply redirection to the specific stage where it is needed, or wrap a compound command in braces to redirect a group. [[Pipes]] explains the process model.

## Security considerations for generated files

Files created by redirection inherit the process umask. A restrictive umask such as 077 produces mode 600 files, which is appropriate for results that may contain sensitive data. A permissive umask such as 000 produces world-writable files, which is dangerous. Check the effective umask before running a job that creates files:

```bash
umask
```

Illustrative output:

```text
0022
```

With 0022, a new file is typically mode 644, readable by everyone. For lab scan results or logs that contain host details, set `umask 077` first. [[Umask]] covers the calculation.

Redirecting to a predictable path in a shared directory creates a symlink risk. If an attacker creates a symbolic link at that path pointing to a sensitive file, the redirect will follow it and overwrite the target. Use private directories, or create files with `mktemp` and then write to the returned path. This is a classic local escalation pattern, discussed in [[Privilege-Escalation-Misconfigurations]].
## Redirection and file modes

A file created by `>` inherits its permissions from the process umask. A restrictive umask is important when the file will contain scan results, logs, or any other sensitive output. Check the effective value and create files deliberately:

```bash
umask
(umask 077; grep -R 'secret' /srv/lab > /tmp/lab-findings.txt)
stat -c '%a %n' /tmp/lab-findings.txt
```

Illustrative output:

```text
0022
600
/tmp/lab-findings.txt
```

The subshell confines the umask change to the command in parentheses, so the rest of the session is unaffected. [[Umask]] explains the calculation, and [[Command-Execution]] explains why a subshell is created. [[Privilege-Escalation-Misconfigurations]] notes that world-readable result files can expose data.

When appending to an existing file, redirection does not change its permissions, so the original mode persists. This is useful for log files that were created with restricted access but can be surprising if the file was created with permissive settings. Verify with `stat` when the data matters.

## Redirection in compound commands

A brace group can be redirected as a unit:

```bash
{
    echo "start"
    date
    echo "end"
} > /tmp/report.txt
```

Illustrative file contents:

```text
start
Tue Nov 24 12:00:00 UTC 2026
end
```

The group runs in the current shell, unlike a subshell in parentheses, so variable assignments inside it persist. [[Command-Execution]] explains the difference between groups and subshells. This pattern is useful for writing structured reports from several commands.

A pipeline can have redirection on individual stages:

```bash
grep 'error' /var/log/syslog 2>/dev/null | tee /tmp/errors.txt > /dev/null
```

Here errors from grep are discarded, tee writes matches to a file, and its standard output is discarded so nothing appears on screen. Each redirection applies only to the stage it follows. [[Pipes]] describes the process model.

## Verify before overwriting

Because `>` truncates before the command runs, a mistyped path can destroy data. Two habits reduce the risk. First, enable `set -o noclobber` in interactive shells that work with important files. Second, use `printf` to check a glob before a destructive command, as described in [[Glob-Patterns]]. [[Aliases]] notes that safety aliases are not a complete protection.

For backups, write to a new file and rename it into place:

```bash
awk '{print}' /etc/passwd > /etc/passwd.new
mv /etc/passwd.new /etc/passwd
```

This pattern avoids leaving a half-written file if the command fails. For configuration files, the rename is atomic on the same filesystem, so readers see either the old or the new version. [[Redirection]] above explains the ordering rules that make this work.
## Summary

Redirection changes standard input, output, and error by duplicating file descriptors before a command runs. The operators are processed left to right, which explains why `> file 2>&1` works and the reversed order does not. Here documents, process substitution, and arbitrary descriptors extend the model. Careful ordering, attention to file permissions, and avoiding unnecessary error suppression make redirection reliable and safe.

## References

- [dup2(2) — Linux manual page](https://man7.org/linux/man-pages/man2/dup2.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [open(2) — Linux manual page](https://man7.org/linux/man-pages/man2/open.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [POSIX shell command language — redirections](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sh.html) — The Open Group, current. Accessed 2026-11-25.
- [Advanced Programming in the UNIX Environment — file descriptors reference](https://www.apuebook.com/) — W. Richard Stevens, current. Accessed 2026-11-25.
- [Bash Hackers Wiki — Redirection](https://wiki.bash-hackers.org/syntax/redirection) — Bash community, current. Accessed 2026-11-25.
