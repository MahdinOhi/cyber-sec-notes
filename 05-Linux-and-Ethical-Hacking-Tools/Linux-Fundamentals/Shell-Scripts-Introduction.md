---
title: Introduction to Shell Scripts
aliases:
  - Bash Scripts
  - Shell Scripting Basics
tags:
  - linux
  - shell
  - scripting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Introduction to Shell Scripts

> [!info]+ Key idea
>
> A shell script is a text file containing commands that a shell executes in sequence. It turns a series of interactive commands into a reusable program, with variables, conditionals, loops, functions, and exit statuses, and it relies on the same parsing and expansion rules as interactive shell use.

## Introduction and purpose

Shell scripting is the glue of Linux administration and security work. It lets you automate repetitive tasks, combine tools, parse their output, and implement logic without writing a compiled program. A script can inventory accounts, rotate logs, parse scan results, or configure a lab in a repeatable way. Because the shell is already present, scripts are quick to write and easy to inspect.

A script is not a different language from the interactive shell. It is the same interpreter reading commands from a file instead of a terminal. This means everything learned about expansion, quoting, redirection, pipes, and exit status applies directly. The differences are that non-interactive shells do not read most startup files, do not expand aliases by default, and have no job control. [[Shells]] and [[Bash]] provide the background.

Scripting matters in cybersecurity because automation is used at every stage: reconnaissance, scanning, log analysis, and reporting. It also matters defensively, because scripts are a common persistence and execution mechanism. Understanding how scripts are parsed and executed is necessary both to write reliable automation and to review scripts safely. This note introduces the foundations; the dedicated Bash scripting notes in this domain cover variables, arrays, conditionals, loops, functions, and error handling in depth.

## The shebang and script execution

A script usually begins with a shebang line:

```bash
#!/usr/bin/env bash
```

The kernel recognises the leading `#!` and uses the rest of the line as the interpreter path. When the script is executed, the kernel starts the named interpreter and passes the script path as its first argument. Using `/usr/bin/env bash` finds bash through PATH, which is more portable than hard-coding `/bin/bash`, though it adds a dependency on env and PATH being correct.

The script must have the executable bit set:

```bash
chmod +x script.sh
```

Then it can be run:

```bash
./script.sh
```

The `./` prefix is required because the current directory is normally not in PATH, for security reasons explained in [[PATH]]. Alternatively, you can invoke the interpreter directly:

```bash
bash script.sh
```

This form ignores the shebang and does not require the executable bit. It is useful for testing but means the script runs under whichever interpreter you name, which may differ from the shebang.

A third way is to source the script:

```bash
source script.sh
```

or the POSIX equivalent `. script.sh`. Sourcing runs the commands in the current shell, so variable changes and function definitions persist. This is fundamentally different from executing and is commonly misunderstood. Use sourcing for configuration files and execution for programs.

A minimal complete script:

```bash
#!/usr/bin/env bash
# Print a greeting and the current date.

set -euo pipefail

name="alice"
echo "Hello, $name"
date '+%Y-%m-%d %H:%M:%S'
```

The `set -euo pipefail` line enables strict error handling, which is discussed below. Comments begin with `#` and run to the end of the line; the shebang is technically a comment to the shell but meaningful to the kernel.

## Variables, quoting, and arguments

Variables are assigned with no spaces around the equals sign:

```bash
count=5
message="hello world"
```

Referenced with a dollar sign, and best quoted:

```bash
echo "$message"
```

Unquoted variables undergo word splitting and pathname expansion, which can turn one value into several words or expand wildcards. [[Quoting-and-Escaping]] explains the precise rules. Single quotes prevent all expansion, while double quotes allow parameter expansion, command substitution, and arithmetic expansion but suppress word splitting and globbing.

Positional parameters hold arguments passed to the script. `$1` is the first, `$2` the second, `$#` the count, `$@` all arguments as separate words, and `$*` all arguments as one word. The safe idiom for iterating over arguments is:

```bash
for item in "$@"; do
    echo "Item: $item"
done
```

Quoting `$@` preserves argument boundaries, which matters when arguments contain spaces.

Environment variables are inherited, while ordinary shell variables are not exported to children. Use `export` when a child process needs a value, as described in [[Environment-Variables-Linux]].

Command substitution captures output into a variable:

```bash
today=$(date '+%Y-%m-%d')
echo "Today is $today"
```

The newer `$(...)` form is preferred over backticks because it nests cleanly. [[Command-Substitution]] covers the mechanism and pitfalls.

## Control flow

Conditionals test a command's exit status:

```bash
if [ -f /etc/passwd ]; then
    echo "passwd exists"
else
    echo "passwd missing"
fi
```

The `[ ... ]` form is a command that returns success or failure; the newer `[[ ... ]]` form is a Bash keyword with safer behaviour and pattern matching. Always quote variables inside tests:

```bash
if [ -n "$name" ]; then
    echo "name is set"
fi
```

Without quotes, an empty variable makes the test malformed, producing errors such as "too many arguments".

Loops come in `for`, `while`, and `until` forms:

```bash
for file in /var/log/*.log; do
    echo "Processing $file"
done

while read -r line; do
    echo "Line: $line"
done < /etc/hosts
```

The `-r` flag to `read` prevents backslashes from being treated as escapes, which is important for exact data handling. Redirecting the loop's input from a file avoids a useless pipeline process. [[Redirection]] and [[Pipes]] explain the mechanisms.

Functions group code:

```bash
usage() {
    echo "Usage: $0 <file>"
}

usage
```

Functions run in the current shell and can modify variables, unlike scripts executed as separate processes. They are preferable to aliases for anything non-trivial, as discussed in [[Aliases]].

## Exit status and error handling

Every command returns an exit status from 0 to 255, where zero means success. The special parameter `$?` holds the most recent status, which is the basis of conditional logic:

```bash
grep -q 'root' /etc/passwd
if [ $? -eq 0 ]; then
    echo "found"
fi
```

The more idiomatic form uses the command directly in the `if`, since `if` tests the status:

```bash
if grep -q 'root' /etc/passwd; then
    echo "found"
fi
```

[[Exit-Codes]] covers conventions and signal-related values.

By default, a shell script continues after a failing command, which can lead to a partial or misleading result. The strict mode line:

```bash
set -euo pipefail
```

changes this. `-e` exits on an unhandled failure, `-u` treats unset variables as errors, and `pipefail` makes a pipeline return failure if any element fails. These settings make scripts fail fast and are widely recommended, though they require careful handling of commands whose failure is expected. For example, `grep` returning 1 when no match is found would terminate a script under `set -e` unless wrapped in a condition or followed by `|| true`.

Trap statements can run cleanup code on exit:

```bash
trap 'rm -f "$tmpfile"' EXIT
```

This is useful for temporary files and is a bridge to [[Signals-Linux-Job]].

## Practical: a small inventory script

The following script lists local accounts with interactive shells and writes them to a timestamped file. It is safe, read-only, and suitable for a lab.

```bash
#!/usr/bin/env bash
set -euo pipefail

output="account_inventory_$(date '+%Y%m%d').txt"

awk -F: '$7 !~ /nologin|false/ {print $1, $3, $7}' /etc/passwd > "$output"

echo "Wrote $(wc -l < "$output") accounts to $output"
```

Explanation of the pieces:

- The shebang selects Bash, and strict mode makes failures visible.
- `output` uses command substitution to include the date; the result is quoted throughout.
- `awk` splits `/etc/passwd` on colons and prints accounts whose shell does not contain nologin or false.
- Redirection writes the result to the file; `>` replaces its contents.
- The final `echo` uses nested command substitution to report the line count.

Save it as `inventory.sh`, make it executable, and run it:

```bash
chmod +x inventory.sh
./inventory.sh
```

Illustrative output:

```text
Wrote 3 accounts to account_inventory_20261124.txt
```

Verify with `cat account_inventory_20261124.txt`. To check syntax before running:

```bash
bash -n inventory.sh
```

To trace execution:

```bash
bash -x inventory.sh
```

The `-x` output shows each command after expansion, which is the fastest way to see why a script behaves unexpectedly.

> [!warning]+ Authorized use only
>
> Write and run scripts only on a local lab VM or an authorized system. Never run a script you have not read, especially as root. Use dummy data and avoid scripts that modify production systems until they have been reviewed and tested.

## Security analysis

Scripts are a double-edged tool in security:

- They automate defensive tasks such as inventory, log review, and configuration checks, making repeatable and auditable work possible.
- They are also an execution mechanism for attackers. A script placed in a startup file, cron job, or service unit can persist across reboots.
- Scripts that interpolate untrusted input into commands can suffer command injection. Always quote variables and avoid `eval` with untrusted data.
- Scripts that use relative command names depend on PATH and can be hijacked; use absolute paths for critical commands.
- Scripts containing credentials expose them to anyone who can read the file; use a secrets manager instead.
- World-writable scripts are dangerous, especially if invoked by a privileged process, because any user can change what they do.

Detection commands:

```bash
find . -type f -name '*.sh' -perm -0002 -print
grep -Rn 'eval\|curl .*|\|wget .*|' ./scripts/ 2>/dev/null
bash -n script.sh
```

World-writable scripts should be corrected with `chmod`. Patterns involving `eval` or piping downloaded content into a shell deserve review. Syntax checking catches malformed scripts. Audit watches on startup files and configuration directories detect persistent script placement, as discussed in [[Privilege-Escalation-Misconfigurations]].

## Advanced: portability and debugging

Portability is a recurring concern. A script using `[[ ... ]]`, arrays, or `set -o pipefail` requires Bash or a compatible shell and will fail under POSIX sh. If a script must run everywhere, restrict it to POSIX syntax and use `#!/bin/sh`. Check behaviour with `shellcheck`, a static analysis tool that warns about quoting problems, unused variables, and portability issues. Install it in a lab with `sudo apt install shellcheck` and run:

```bash
shellcheck script.sh
```

Its diagnostics are educational and significantly improve script quality.

Debugging goes beyond `bash -x`. The `PS4` variable controls the trace prefix and can include the line number with `PS4='+${BASH_SOURCE}:${LINENO}: '`, making traces far more useful. The `set -v` option prints input lines as they are read, while `-x` prints commands as they are executed. Combining them shows both the original and expanded forms.

Performance matters for large inputs. Every external command creates a process, as described in [[Command-Execution]], so loops that call `grep` or `sed` once per line are slow. Replacing them with a single `awk` or Python process is often dramatically faster. This is an optimisation to apply after correctness is established.

Finally, scripts should document their purpose, arguments, and prerequisites in comments. A short header explaining what the script does and how to run it is worth more than clever code. This habit makes scripts reviewable, which is a security benefit as much as a usability one.

## Common mistakes and misconceptions

Putting spaces around the equals sign in an assignment turns it into a command and fails.

Forgetting to quote variables leads to word splitting and globbing, which corrupts values with spaces.

Expecting aliases to work in a script is wrong; use functions.

Sourcing a script when you meant to execute it changes the current shell, which can have unintended effects.

Assuming a script continues safely after a failed command is complacent; use strict mode deliberately.

Using `eval` with untrusted input creates command-injection vulnerabilities.

## A second worked example with validation

The first example in this note performed a read-only inventory. A slightly more complex script demonstrates argument validation and safe file handling. It counts lines in a file supplied by the user:

```bash
#!/usr/bin/env bash
set -euo pipefail

if [ "$#" -ne 1 ]; then
    echo "Usage: $0 <file>" >&2
    exit 2
fi

file=$1

if [ ! -f "$file" ] || [ ! -r "$file" ]; then
    echo "Error: cannot read '$file'" >&2
    exit 1
fi

printf 'lines: %s\n' "$(wc -l < "$file")"
```

Illustrative output:

```text
lines: 45
```

Several habits are worth noting. The shebang uses `env` for portability. Strict mode makes failures visible. The argument count is checked before use, with status 2 for misuse, following the convention in [[Exit-Codes]]. The file is quoted everywhere, so names with spaces work. Error messages go to standard error with `>&2`, which keeps them separate from normal output; [[Redirection]] explains the operator. Finally, the script exits explicitly with meaningful statuses.

## Reading and reviewing scripts safely

Before running an unfamiliar script, read it. The following commands help:

```bash
head -50 script.sh
bash -n script.sh
shellcheck script.sh
```

The first shows the beginning, the second checks syntax without executing, and the third performs static analysis. [[Bash]] describes the trace option `bash -x`, which shows commands after expansion when a script is run in a safe environment. Never run an untrusted script as root, and avoid piping downloaded content directly into a shell, because the code executes before you can inspect it.

Review scripts for a short list of dangerous patterns: unquoted variables, `eval`, `rm -rf` with variables, relative command names in privileged scripts, and secrets embedded as literals. [[Quoting-and-Escaping]], [[PATH]], and [[Privilege-Escalation-Misconfigurations]] explain why each matters. ShellCheck flags most of them automatically.

## Script organization and documentation

A longer script benefits from a consistent structure: a header comment describing purpose and usage, configuration variables near the top, function definitions, a `main` function, and a final call. This makes the script readable from top to bottom and easier to test in pieces.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Inventory local accounts with interactive shells.
# Usage: inventory.sh [output_file]

OUTPUT=${1:-inventory.txt}

main() {
    awk -F: '$7 !~ /nologin|false/ {print $1, $3, $7}' /etc/passwd > "$OUTPUT"
    echo "wrote $OUTPUT" >&2
}

main "$@"
```

Illustrative output:

```text
wrote inventory.txt
```

Passing arguments to `main` with `"$@"` preserves boundaries, as discussed in [[Quoting-and-Escaping]]. Keeping all logic inside functions makes it possible to source the file and call individual functions during testing without running the whole script.

## When a shell script is the wrong tool

Shell scripts excel at gluing programs together, but they are poor at binary data, complex data structures, floating-point arithmetic, and anything requiring sophisticated parsing. For those tasks, Python is usually a better choice. A script that parses JSON should use `jq` or Python rather than regex and shell string manipulation; [[Regular-Expressions]] explains why regex is not a parser for nested formats.

Shell scripts are also a poor choice for large-scale data processing, where a single awk or Python process avoids the cost of many forks described in [[Command-Execution]]. The practical rule is to use the shell for orchestration and small transformations, and a real programming language for computation and structured data. Recognising the boundary produces scripts that are shorter, faster, and easier to maintain.

## Script security checklist

Before deploying a script, confirm the following: inputs are validated, variables are quoted, external commands use absolute paths where privilege is involved, no secrets are embedded, temporary files are created with `mktemp` and cleaned with a trap, error messages go to standard error, and status values are meaningful. File permissions should be restrictive, especially for scripts invoked by another user or by a scheduled task. [[Privilege-Escalation-Misconfigurations]] explains how writable scripts become escalation paths.
## Summary

A shell script is a sequence of shell commands in a file, interpreted with the same rules as interactive use. A shebang selects the interpreter, variables and arguments provide input, control flow adds logic, and exit status drives decisions. Strict mode and syntax checking make scripts reliable, while careful quoting and absolute paths make them safe. Scripts are central to Linux automation and to security, both as defensive tools and as a persistence mechanism that must be audited.

## References

- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/) — Free Software Foundation, current. Accessed 2026-11-25.
- [ShellCheck documentation](https://github.com/koalaman/shellcheck) — ShellCheck project, current. Accessed 2026-11-25.
- [Bash Beginners Guide — The Linux Documentation Project](https://tldp.org/LDP/Bash-Beginners-Guide/html/) — TLDP, current. Accessed 2026-11-25.
- [POSIX shell command language](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sh.html) — The Open Group, current. Accessed 2026-11-25.
- [Bash Hackers Wiki](https://wiki.bash-hackers.org/) — Bash community, current. Accessed 2026-11-25.
