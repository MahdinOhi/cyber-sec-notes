---
title: Bash Script Structure
aliases:
  - Bash Script Anatomy
  - Shell Script Layout
tags:
  - bash
  - scripting
  - linux
  - automation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Script Structure

> [!info]+ Key idea
> A Bash script is a plain text file that the Bash interpreter reads and executes one line at a time. A well-structured script follows a predictable layout: an interpreter line, safety settings, declarations, function definitions, and one clearly marked entry point that calls those functions in a deliberate order.

## 1. Fundamentals: what a script really is

A shell is a program that reads commands and starts other programs on your behalf. When you type a command at a terminal you are talking to an interactive shell. A shell script is the same thing, but the commands are stored in a file so they can be replayed, reused, scheduled, and shared.

Bash (the Bourne Again SHell) is the default shell on most Linux distributions. It appeared in 1989 as a free replacement for the older Bourne shell (`sh`), and it added features such as command history, job control, and arrays. Because Bash is installed almost everywhere and can call any Linux command, it became the standard "glue" language for system administration and security automation.

Scripts matter in cybersecurity for a simple reason: repetitive work is error-prone. An analyst who manually checks user accounts on fifty machines will eventually miss one. A script performs the same check every time, in the same order, and leaves a record. That repeatability is the foundation of auditing, monitoring, and incident response.

A script can be as short as one line, but a script that other people must trust needs structure. Structure is not decoration. It makes the script readable, testable, and safer to change. The rest of this note describes the structure used throughout the Bash notes in this domain.

## 2. The anatomy of a script

Every script in this textbook is built from the same layers. The layers appear in a fixed order so a reader always knows where to find each piece.

```mermaid
flowchart TD
    A["Shebang line"] --> B["Header comment"]
    B --> C["Strict mode settings"]
    C --> D["Constants and variables"]
    D --> E["Function definitions"]
    E --> F["main function"]
    F --> G["Entry point guard"]
    G --> H["Exit status"]
```

The diagram shows the flow from the top of the file to the bottom. The interpreter line comes first because the kernel needs it before the file can run at all. Strict mode comes before any real code so its protections apply to everything that follows. Functions are defined before they are called, and the actual work is triggered only at the very end. This order prevents a script from doing anything before all of its definitions and safety rules exist.

### 2.1 The shebang

The first line of an executable script is called a shebang (also written as a hashbang). It begins with the characters `#!` followed by the path to an interpreter.

```bash
#!/usr/bin/env bash
```

This line tells the operating system's program loader which interpreter should read the file. When you run `./report.sh`, the kernel sees `#!`, reads `/usr/bin/env bash`, and starts that interpreter with the script filename as its argument.

There are two common forms. The first is `#!/bin/bash`, which names the interpreter directly. The second is `#!/usr/bin/env bash`, which uses the `env` command to find `bash` in the current PATH (the list of directories the shell searches for commands). The `env` form is more portable because Bash is not always installed at exactly `/bin/bash`; on some systems it lives at `/usr/local/bin/bash`. For a controlled lab VM either form works. For scripts that must run on several distributions, prefer the `env` form.

> [!warning]+ The shebang must be the very first line
> A blank line or a comment above `#!` makes the kernel treat the file as something else. If you see "cannot execute binary file" when running a script, check the first line and check that the file has no Windows carriage returns. A file edited on Windows may contain CRLF line endings; the `dos2unix` command or `sed -i 's/\r$//' file.sh` removes them.

### 2.2 The header comment

A short block of comments after the shebang records the script's purpose, author, version, and expected environment. Comments begin with `#` and are ignored by the interpreter. They are not wasted space: they are the only documentation that travels with the file.

```bash
# system_info.sh - collect basic host facts for an authorized lab audit
# Version 1.0 - 2026-11-25
# Usage: ./system_info.sh [output_file]
# Runs on Ubuntu 24.04 and Kali 2025.x with coreutils and procps installed.
```

Notice that the usage line describes how to call the script. This becomes essential once the script accepts arguments, which is covered in [[Bash-Arguments]].

### 2.3 Strict mode

Strict mode is a set of three shell options that turn silent failures into loud ones. It is enabled with one line:

```bash
set -euo pipefail
```

Each letter changes a specific behaviour:

| Option | Name | What it changes |
|---|---|---|
| `-e` | errexit | Exit immediately if a simple command returns a non-zero status. |
| `-u` | nounset | Treat an unset variable as an error instead of expanding it to an empty string. |
| `-o pipefail` | pipefail | Make a pipeline return the rightmost non-zero status, not just the last command's status. |

Without `-e`, a script keeps running after a failed command. If a backup command fails but the script continues to print "backup successful", the operator is misled. With `-e`, the script stops at the failure.

Without `-u`, a misspelled variable expands to nothing. A command such as `rm -rf "$TARGET_DIR"` where `TARGET_DIR` was never set becomes `rm -rf ""`, which is harmless, but the same mistake with a path built from several variables can delete the wrong directory. With `-u`, the script refuses to run and names the unset variable.

Without `pipefail`, a pipeline like `grep pattern file | wc -l` reports success even when `grep` failed to find the file, because `wc` succeeded. With `pipefail`, the pipeline reports the failure. Pipes are explained in detail in [[Bash-Pipes]].

> [!important]+ Strict mode is a safety net, not a substitute for checks
> Strict mode does not validate input, escape untrusted data, or guarantee that a command did what you intended. You still need explicit checks, which are taught in [[Bash-Error-Handling]] and [[Secure-Shell-Scripting]].

### 2.4 Declarations, functions, and the entry point

After strict mode come constants and variables. Values that never change, such as a log path or a version string, are conventionally written in upper case. Values that change during execution use lower case. Variables are the subject of [[Bash-Variables]].

Functions are named blocks of code. Defining them before the entry point keeps the main logic short and readable. A typical main function calls the other functions in order and returns a status. Functions are covered in [[Bash-Functions]].

The last two lines of a script are usually a guard and an exit:

```bash
main "$@"
exit 0
```

The guard calls `main` only when the file is executed directly, not when it is sourced by another script. The exact form of that guard is explained in [[Bash-Functions]]. Ending with an explicit exit code makes the script's result predictable for callers and for cron, which is covered in [[Cron-Jobs]].

## 3. Technical internals: what happens when a script runs

Understanding the execution sequence helps you diagnose failures. When you run `./system_info.sh` from an interactive shell, the following happens.

First, the shell calls the `fork` system call (a kernel operation that creates a new process) and the child process calls `execve` (a kernel operation that replaces a process image with a new program). The kernel reads the first two bytes of the file. Seeing `#!`, it parses the rest of the first line as the interpreter path and any single optional argument. It then executes that interpreter, passing the script path as the final argument.

The interpreter opens the script and reads it line by line. Bash does not compile the script into machine code. It performs parsing, expands variables and wildcards, then executes each command. For external commands such as `uname` or `whoami`, Bash forks another process and runs the program from the filesystem. For built-in commands such as `cd`, `read`, and `test`, Bash performs the action inside its own process.

This distinction matters for performance and for security. A loop that calls an external command fifty thousand times creates fifty thousand processes and is slow. The same loop using Bash built-ins stays in one process. It also matters for trust: an external command is resolved through PATH, so an attacker who can write to a directory early in PATH can substitute a malicious program. Defensive scripts use absolute paths or set a known PATH, which is discussed in [[Secure-Shell-Scripting]].

## 4. Practical: a complete system information script

The following script collects basic facts about the host and writes them to standard output or to a file. It is complete and runnable on Ubuntu 24.04 or Kali 2025.x. It uses only coreutils and procps, which are installed by default on both.

```bash
#!/usr/bin/env bash
# system_info.sh - collect basic host facts for an authorized lab audit
# Version 1.0 - 2026-11-25
# Usage: ./system_info.sh [output_file]
# Only run on systems you own or are authorized to audit.

set -euo pipefail

HOSTNAME_CMD="$(command -v hostname)"
UNAME_CMD="$(command -v uname)"
DATE_CMD="$(command -v date)"

get_kernel() {
    "$UNAME_CMD" -s -r -m
}

get_os() {
    if [[ -r /etc/os-release ]]; then
        # shellcheck source=/dev/null
        source /etc/os-release
        printf '%s %s\n' "$NAME" "$VERSION_ID"
    else
        printf '%s\n' "unknown"
    fi
}

get_uptime() {
    "$UNAME_CMD" -s
    uptime -p
}

get_disk() {
    df -h / | awk 'NR==2 {print "root filesystem: " $2 " total, " $5 " used"}'
}

main() {
    local output_file="${1:-/dev/stdout}"
    {
        printf '=== System information report ===\n'
        printf 'Generated: %s\n' "$("$DATE_CMD" '+%Y-%m-%d %H:%M:%S %Z')"
        printf 'Hostname: %s\n' "$("$HOSTNAME_CMD")"
        printf 'Kernel: %s\n' "$(get_kernel)"
        printf 'OS: %s\n' "$(get_os)"
        printf 'Uptime: '
        get_uptime
        get_disk
        printf '=== End of report ===\n'
    } > "$output_file"
}

main "$@"
exit 0
```

### 4.1 Line-by-line explanation

Lines 1 to 5 are the shebang and header comment. The shebang uses `env` so the script works if Bash is not at `/bin/bash`. The comment states the purpose, version, usage, and the authorization boundary.

Line 7 enables strict mode. Every command after it is subject to errexit, nounset, and pipefail.

Lines 9 to 11 store the full paths of three commands in variables. `command -v` prints the path of a command that the shell would execute. Resolving the path once, at startup, means later calls do not depend on whatever PATH happens to be active. This is a small example of defensive scripting.

Lines 13 to 15 define `get_kernel`. It calls `uname` with three flags: `-s` prints the kernel name, `-r` prints the kernel release, and `-m` prints the machine architecture. The quoted variable `"$UNAME_CMD"` is the resolved path. Quoting around variables is explained in [[Bash-Variables]].

Lines 17 to 25 define `get_os`. The `-r` test inside `[[ ... ]]` asks whether `/etc/os-release` exists and is readable. `source` reads that file into the current shell, which defines variables such as `NAME` and `VERSION_ID`. The `shellcheck source=/dev/null` comment is a directive that tells the `shellcheck` linter not to complain about a file it cannot inspect at analysis time. If the file is missing, the script prints `unknown` rather than failing, because a missing file is an expected condition here. Notice that `set -u` would otherwise make an undefined `VERSION_ID` an error; sourcing the file defines it.

Lines 27 to 30 define `get_uptime`. It prints the kernel name and then calls `uptime -p`, which prints the time in a human-readable "up X hours, Y minutes" form.

Lines 32 to 34 define `get_disk`. The pipeline `df -h / | awk ...` lists filesystem usage for the root partition. `df -h` prints sizes in human-readable units such as `G` and `M`. The `awk` program selects the second line (`NR==2`, because line 1 is a header) and prints field 2 (total size) and field 5 (used percentage). Command substitution, the `$(...)` syntax, captures the output of a command as a string.

Lines 36 to 49 define `main`. Line 37 uses parameter expansion `${1:-/dev/stdout}` to take the first argument if present and otherwise use `/dev/stdout`, a special file that is a synonym for standard output. This is a default-value pattern covered in [[Bash-Arguments]]. Lines 38 to 48 are a grouped command inside braces `{ ... }`, and the redirection `> "$output_file"` at line 48 applies to the whole group, so every `printf` goes to the same destination. Grouping and redirection are covered in [[Bash-Redirection]]. The quoted `"$output_file"` keeps a filename with spaces intact.

Lines 50 and 51 call `main` with `"$@"`, which forwards every argument the script received, then exit with status 0 to signal success.

### 4.2 Illustrative output

The following output is illustrative. It was produced on a lab VM and is shown to demonstrate the report format, not as a verified universal result. Your kernel, hostname, and disk sizes will differ.

```text
=== System information report ===
Generated: 2026-11-25 09:14:02 UTC
Hostname: seclab-01
Kernel: Linux 6.8.0-48-generic x86_64
OS: Ubuntu 24.04.1 LTS 24.04
Uptime: Linux
up 3 hours, 12 minutes
root filesystem: 25G total, 41% used
=== End of report ===
```

To save the report instead of printing it, run `./system_info.sh report.txt`. To verify the file, use `cat report.txt` or `wc -l report.txt`.

### 4.3 Making the script runnable

A new script is created with permissions `0644`, which means only the owner can write it and nobody can execute it. The `chmod` command changes permissions:

```bash
chmod u+x system_info.sh
./system_info.sh
```

`chmod u+x` adds execute permission for the user (owner). Running `./system_info.sh` works because the `./` prefix tells the shell to look in the current directory rather than in PATH. Before running any script, check its syntax without executing it:

```bash
bash -n system_info.sh
```

The `-n` option parses the script and reports syntax errors without running any command. This is the first step in [[Bash-Debugging]].

## 5. Security analysis

A script is a program, and programs inherit the privileges of the user who runs them. A script run as root can delete any file on the system. This is why every script in this domain carries an authorization note in its header.

The main attack surfaces of a script are its interpreter path, its PATH, its input, and the files it writes. An attacker who controls the shebang path, or who can place a fake `uname` earlier in PATH, can make the script run different code. Resolving commands with `command -v` at startup and using absolute paths reduces this risk. Input validation prevents a malicious argument from becoming a shell command; that subject is developed in [[Bash-Arguments]] and [[Secure-Shell-Scripting]]. Writing output to a predictable path in a world-writable directory such as `/tmp` creates a race condition; the safe pattern using `mktemp` is shown in [[Bash-File-Handling]].

The script above only reads system information, so its impact is limited. A script that changes system state must be reviewed more carefully, and every such demonstration in this textbook is restricted to an authorized lab such as a local VM on `192.168.56.0/24`.

> [!tip]+ Detection and remediation
> To detect unexpected script activity, enable the audit framework (the Linux auditing subsystem) with a rule on `execve` for your script path, and review logs with `ausearch`. On a lab host this is as simple as `sudo auditctl -w /usr/local/bin/system_info.sh -p x -k script_exec`. Remediation for an abused script is to remove unnecessary write permissions, place it in a root-owned directory, and validate all inputs.

## 6. Advanced practice

For scripts that must run under both Bash and POSIX shells, replace Bash-specific syntax with POSIX equivalents and use `#!/bin/sh`. This sacrifices arrays and `[[ ]]` but improves portability. Most lab work assumes Bash, so portability is not required here.

Larger scripts are split into a main file and sourced libraries. A library file contains only function definitions and ends with a success status. The main file sources it with `source /path/to/library.sh`. This is a common pattern in professional automation and is revisited in [[Bash-Functions]].

Version control is part of structure. Store scripts in a Git repository, commit after each change, and review the diff before deployment. A script that changes behaviour without a recorded reason is hard to trust during an incident.

Finally, use a linter. `shellcheck` analyses shell scripts for common bugs and security issues. Running `shellcheck system_info.sh` on the script above reports style hints and confirms there are no quoting errors. The tool is explained fully in [[Bash-Debugging]].

## 7. Common mistakes

A frequent mistake is enabling strict mode in the middle of a script. Options affect only commands that follow them, so a failure before `set -e` is ignored. Put strict mode near the top, immediately after the header comment.

Another mistake is doing real work at the top level of the file. When a script is sourced by another script, top-level commands run immediately and can have side effects. Putting all work in `main` and guarding the call prevents this.

A third mistake is forgetting the exit status. A script that ends with a failing command but then runs a successful `echo` returns 0, hiding the failure. End with `exit 0` only after checking that the work truly succeeded; otherwise propagate the real status with `exit $?`. Exit statuses are the subject of [[Bash-Exit-Status]].

## References

- [GNU Bash Manual, "Shell Scripts"](https://www.gnu.org/software/bash/manual/bash.html#Shell-Scripts) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "The Set Builtin"](https://www.gnu.org/software/bash/manual/bash.html#index-set) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`bash(1)` man page](https://man7.org/linux/man-pages/man1/bash.1.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "ShellCheck - shell script analysis tool"](https://www.shellcheck.net/wiki/) — ShellCheck contributors, current. Accessed 2026-11-25.
- [Ubuntu 24.04 Documentation, "Command Line"](https://help.ubuntu.com/stable/ubuntu-help/terminal.html) - Canonical, 2024. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide"](https://tldp.org/LDP/abs/html/) - Mendel Cooper, current. Accessed 2026-11-25.
- [POSIX Shell Command Language, IEEE Std 1003.1-2017](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html) - IEEE and The Open Group, 2017. Accessed 2026-11-25.
- [Linux Audit Documentation, "auditctl(8)"](https://man7.org/linux/man-pages/man8/auditctl.8.html) - Linux audit project, current. Accessed 2026-11-25.
