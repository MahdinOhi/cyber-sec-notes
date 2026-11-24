---
title: Bash Debugging
aliases:
  - Debugging Shell Scripts
  - Bash set -x
tags:
  - bash
  - scripting
  - debugging
  - shellcheck
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Debugging

> [!info]+ Key idea
> Debug shell scripts in layers: check syntax with `bash -n`, find common bugs with ShellCheck, trace execution with `set -x` and a rich `PS4`, then use targeted `printf` checks or `bashdb` for stubborn problems.

## 1. Fundamentals: why debugging shell scripts is different

Shell scripts fail in ways compiled programs do not. A variable may expand to nothing, a glob may match unexpected files, or a command may be found in a different PATH entry. Errors often appear far from their cause: a misquoted variable at line ten may cause a failure at line fifty.

Bash has no compiler to catch type errors, so debugging is about observing expansion and control flow. The good news is that the tools are built in and require no special setup. The process has layers: first verify the script parses, then check it statically, then watch it run.

> [!note]+ A layer-by-layer workflow
> 1. `bash -n script.sh` finds syntax errors without running anything.
> 2. `shellcheck script.sh` finds common logical and security bugs.
> 3. `bash -x script.sh` shows every command and its expanded arguments.
> 4. `printf` checks inspect a specific value at a specific point.
> 5. `bashdb` provides breakpoints for complex scripts.

## 2. Layer one: syntax checking with bash -n

The `-n` option tells Bash to read and parse the script without executing it:

```bash
bash -n script.sh
```

If the script has a missing `fi`, an unclosed quote, or a bad `[[ ]]` expression, Bash reports the file and line number and returns non-zero. No command is run, so this is safe even on a script whose behaviour you do not trust.

Common syntax errors caught by `-n`:

- Missing `fi`, `done`, or `esac` closing keywords.
- Missing `then` after `if`.
- Unbalanced quotes or parentheses.
- Invalid arithmetic expressions such as a stray space in `(( i = = 1 ))`.

A script that passes `-n` is syntactically valid but may still be logically wrong. The remaining layers address that.

## 3. Layer two: ShellCheck

ShellCheck is a static analyser that reads shell scripts and reports patterns known to cause bugs. It is not a debugger; it does not execute anything. It is installed from the distribution repository:

```bash
sudo apt install shellcheck
shellcheck script.sh
```

On Ubuntu 24.04 and Kali 2025.x the package is available in the default repositories. ShellCheck reports warnings with codes, a line number, and a short explanation. A few important codes are:

| Code | Meaning |
|---|---|
| SC2086 | Double quote to prevent globbing and word splitting |
| SC2162 | `read` without `-r` mangles backslashes |
| SC2181 | Check exit status directly instead of using `$?` |
| SC2002 | Useless use of `cat` |
| SC2155 | Declare and assign separately to avoid masked return status |
| SC2317 | Command appears unreachable |

Each code has a wiki page with examples and fixes at `https://www.shellcheck.net/wiki/<CODE>`. The tool can also run online at shellcheck.net, but for scripts that handle sensitive data, use the local installation so code is not uploaded.

ShellCheck sometimes produces false positives, particularly around variables set indirectly or sourced files. Suppress a specific warning only after understanding it:

```bash
# shellcheck disable=SC2086
```

Use `shellcheck source=path/to/file.sh` to tell the linter about a sourced file it cannot infer. The directive `# shellcheck source=/dev/null` suppresses the warning for a dynamically resolved source, as used in [[Bash-Script-Structure]].

Make ShellCheck part of the edit loop: run it after every meaningful change, not only at the end. A clean ShellCheck result does not prove correctness, but it removes a large class of common mistakes.

## 4. Layer three: execution tracing with set -x

The `-x` option, also called xtrace, prints each command to stderr just before executing it, after expansions have been applied:

```bash
set -x
```

Or run the script with the option enabled from the command line:

```bash
bash -x script.sh arg1 arg2
```

Each traced line is prefixed by the value of the `PS4` variable, which defaults to `+ `. The output shows what the command actually became after variable and wildcard expansion, which is exactly what you need when a path contains a space or a variable is empty.

A richer `PS4` adds the line number and function name:

```bash
export PS4='+ ${BASH_SOURCE[0]}:${LINENO}:${FUNCNAME[0]:-main}(): '
```

`BASH_SOURCE[0]` is the script file, `LINENO` is the current line, and `FUNCNAME[0]` is the current function. The `:-main` default handles top-level code. With this setting, a trace line tells you precisely where a command originated.

To trace only a section, enable and disable xtrace around it:

```bash
set -x
suspect_function arg
set +x
```

This limits output and avoids flooding the terminal in a loop with thousands of iterations.

> [!warning]+ Tracing can leak secrets
> Xtrace prints expanded values, including passwords and tokens passed as arguments. Never trace a section that handles credentials. To redirect trace output to a file, use `BASH_XTRACEFD` with an open descriptor, and protect that file with mode `600`.

To send traces to a dedicated file descriptor:

```bash
exec 5> /var/tmp/trace.log
BASH_XTRACEFD=5
set -x
```

The `BASH_XTRACEFD` variable, available in Bash 4.1 and later, directs trace output to the given descriptor. Close it with `exec 5>&-` when done.

## 5. Layer four: targeted printf checks

When tracing produces too much output, inspect a specific value directly:

```bash
printf 'DEBUG target=<%s> count=<%s>\n' "$target" "$count" >&2
```

Angle brackets make empty values and leading or trailing spaces visible. Send debug output to stderr so it does not contaminate data on stdout. Use `printf %q` to reveal hidden characters:

```bash
printf 'DEBUG value=%q\n' "$value" >&2
```

The `%q` format produces a shell-quoted representation, showing escapes for newlines, tabs, and other control characters. This is useful when a value "looks right" but comparisons fail.

Remove debug prints before finalising a script, or guard them behind a variable:

```bash
DEBUG=0
(( DEBUG )) && printf 'DEBUG value=%q\n' "$value" >&2
```

A more robust form uses a small function that checks the flag, as described in [[Bash-Logging]].

## 6. Layer five: interactive debugging with bashdb

`bashdb` is a debugger for Bash scripts, providing breakpoints, stepping, and variable inspection. It is a separate package and may not be installed by default:

```bash
sudo apt install bashdb
bashdb script.sh
```

Inside bashdb, commands include `break <line>` to set a breakpoint, `run` to start, `next` to step over, `step` to step into, `print <expr>` to show a value, and `continue` to resume. This is useful for large scripts where tracing produces too much output to read.

For most audit scripts, xtrace plus targeted `printf` checks is sufficient. bashdb becomes valuable when control flow is complex, such as nested conditionals with many branches.

## 7. Diagnosing specific failure patterns

A command not found with status 127 usually means a PATH problem or a typo. Resolve commands with `command -v name` and check the value. Cron jobs are a common source of this failure, as explained in [[Cron-Jobs]].

A permission denied error with status 126 means a command was found but cannot run. Check with `ls -l` for the execute bit and confirm the filesystem is not mounted with `noexec`.

An unbound variable error comes from `set -u`. Identify which variable was never assigned. It is often a misspelling or a positional parameter that was not supplied. Use `${var:-default}` when an empty value is acceptable.

A pipeline that returns failure under `set -o pipefail` may be a normal non-zero exit from `grep` or SIGPIPE from `head`. Trace the pipeline with `set -x` and check each stage's status individually.

A loop that never terminates usually has a condition that never changes, such as a missing increment. Add a bounded counter during debugging:

```bash
guard=0
while condition; do
    guard=$((guard + 1))
    (( guard < 1000 )) || { printf 'loop guard hit\n' >&2; break; }
    ...
done
```

A variable that changes unexpectedly is often global when it should be local. Check every function for `local` declarations, as taught in [[Bash-Functions]].

## 8. Security analysis

Debug output is a disclosure channel. Xtrace reveals expanded arguments, `printf %q` reveals exact values, and bashdb can print any variable. On a script that handles credentials, debugging must be done with dummy values in a lab, never with real secrets.

Trace files must be protected with mode `600` and removed after debugging. Leaving a trace file in `/tmp` can expose internal paths and data. Register an EXIT trap to remove it, as in [[Bash-Signal-Handling]].

ShellCheck reduces security bugs by flagging unquoted expansions and other risky patterns, but it is not a security scanner. It will not detect a flawed trust boundary or an allowlist that is too broad. Human review remains necessary; [[Secure-Shell-Scripting]] covers those practices.

> [!warning]+ Authorized lab only
> All debugging examples operate on local scripts and dummy data. Run them in an authorized lab environment. Do not trace scripts that process real credentials or production data.

## 9. Practical: debugging a broken script

Consider this deliberately broken script:

```bash
#!/usr/bin/env bash
set -euo pipefail
target=$1
for file in $(find "$target" -name '*.log'); do
    echo "checking $file"
    grep -q error $file
done
```

Running `bash -n` passes. Running `shellcheck` reports SC2086 on the unquoted `$file` in grep and flags the `for` loop over command output. Running `bash -x` shows that a filename with a space is split into two arguments. The fixed version uses a NUL-delimited loop and quoted expansions:

```bash
#!/usr/bin/env bash
set -euo pipefail
target="${1:?usage: script TARGET}"
while IFS= read -r -d '' file; do
    printf 'checking %s\n' "$file"
    if ! grep -q -- error "$file"; then
        printf 'no error in %s\n' "$file"
    fi
done < <(find "$target" -name '*.log' -type f -print0)
```

The fix applies lessons from [[Bash-Variables]], [[Bash-Loops]], and [[Bash-Error-Handling]]: quote the argument, validate presence, read with NUL delimiters, use `printf`, and check the grep status deliberately. Running ShellCheck again produces no warnings, and `bash -x` shows each filename as a single argument.

## 10. Common mistakes

Running a script with `sh script.sh` when it uses Bash features. This silently uses a different shell. Run with `bash script.sh` or execute the file directly using its shebang.

Trusting that a script works because it has no syntax errors. Syntax checking does not detect logic errors.

Leaving xtrace enabled in a production script. It floods logs and leaks values.

Adding debug output to stdout, which corrupts data consumed by pipelines. Use stderr.

Suppressing ShellCheck warnings without understanding them. Read the wiki page for each code.

Debugging only the final script. Run checks after each edit so a bug is isolated to a small change.

## 11. A full debugging session

This example walks through a realistic failure. A student writes a script that should count files ending in `.log` under a directory, but reports zero every time.

```bash
#!/usr/bin/env bash
set -euo pipefail
dir="$1"
count=0
find "$dir" -name '*.log' | while read f; do
    count=$((count + 1))
done
echo "count=$count"
```

Step one, `bash -n debugme.sh`, passes, so there is no syntax error.

Step two, `shellcheck debugme.sh`, reports SC2162 for `read` without `-r` and warns about `echo`. It does not report the real bug, which shows that a linter is not exhaustive.

Step three, run with tracing and a dummy directory:

```bash
bash -x debugme.sh /var/log | tail -n 8
```

The trace shows `+ count=0`, then `+ find /var/log -name '*.log'`, then a series of `+ read f` lines inside a subshell, and finally `+ echo count=0`. The key observation is that the increments happen in a child process.

Step four, add a targeted check inside the loop:

```bash
printf 'DEBUG count=%d pid=%d\n' "$count" "$$" >&2
```

This prints the counter and shell PID. The PID inside the loop differs from the PID after it, confirming the subshell problem.

Step five, apply the fix from [[Bash-Loops]]: replace the pipe with process substitution, add `-r`, quote the variable, and use `printf`.

```bash
#!/usr/bin/env bash
set -euo pipefail
dir="${1:?usage: script DIR}"
count=0
while IFS= read -r -d '' f; do
    count=$((count + 1))
done < <(find "$dir" -name '*.log' -type f -print0)
printf 'count=%d\n' "$count"
```

Re-run `bash -n`, `shellcheck`, and a traced execution. The count now matches `find "$dir" -name '*.log' -type f | wc -l`. Finally, remove all debug prints before finishing.

### Choosing the right tool

| Symptom | Best tool |
|---|---|
| Syntax error at a line | `bash -n` |
| Unquoted variable, useless cat | ShellCheck |
| Wrong expansion or missing argument | `bash -x` with PS4 |
| One value is wrong | targeted `printf '%q'` |
| Complex branching | bashdb breakpoints |
| Job fails only under cron | minimal-environment test in [[Cron-Jobs]] |

Using the lightest tool that answers the question saves time. Most script bugs are found by ShellCheck plus a short trace, which is why those two belong in every edit loop.

## 13. Debugging checklist

1. Run `bash -n script.sh` and fix every syntax error first.
2. Run `shellcheck script.sh` and understand each warning before suppressing it.
3. Run the script with `bash -x` and a small, controlled input.
4. Set a descriptive `PS4` if you need line numbers and function names.
5. Check the expansion of any value that looks wrong with `printf '%q'`.
6. Verify that counters and arrays survive loops; use process substitution if they do not.
7. Check command resolution with `command -v` when you see status 127.
8. Confirm the shell being used; run with `bash`, not `sh`.
9. Reproduce the failure under a minimal environment if it happens only in cron.
10. Remove tracing and debug prints, then re-run steps 1 and 2.

This checklist turns debugging into a repeatable procedure. It is deliberately ordered from the cheapest check to the most expensive, so a syntax error is never investigated with a debugger.

## 14. Final verification

After a debugging session, the script should be left in a state another person can trust. Run `bash -n`, then ShellCheck, then one normal execution with lab data. Compare the output against the expected result and against the underlying commands where possible. Remove every temporary debug file with an EXIT trap or by hand, and confirm no trace file remains in `/var/tmp`.

Record what the bug was and how it was fixed in the script's header comment if the fix is non-obvious. A note such as "loop uses process substitution so the counter stays in the parent shell" prevents a future edit from reintroducing the subshell bug. This is a small amount of documentation that pays for itself the next time the script is changed.

## References

- [GNU Bash Manual, "The Set Builtin"](https://www.gnu.org/software/bash/manual/bash.html#index-set) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "Shell Variables"](https://www.gnu.org/software/bash/manual/bash.html#Shell-Variables) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [ShellCheck project documentation](https://github.com/koalaman/shellcheck) - ShellCheck contributors, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2086: Double quote to prevent globbing and word splitting"](https://www.shellcheck.net/wiki/SC2086) - ShellCheck contributors, current. Accessed 2026-11-25.
- [bashdb project documentation](https://bashdb.sourceforge.io/) - bashdb contributors, current. Accessed 2026-11-25.
- [`bash(1)` man page](https://man7.org/linux/man-pages/man1/bash.1.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Debugging"](https://tldp.org/LDP/abs/html/debugging.html) - Mendel Cooper, current. Accessed 2026-11-25.
- [Ubuntu 24.04 Package Archive, "shellcheck"](https://packages.ubuntu.com/noble/shellcheck) - Canonical, 2024. Accessed 2026-11-25.
