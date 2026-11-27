---
title: Bash Scripting Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - linux
  - bash
  - scripting
url: https://www.gnu.org/software/bash/manual/
related_modules:
  - 02-System-Security/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 15-References-and-Resources/
---

# Bash Scripting Cheat Sheet

> [!info]+ Key idea
>
> A Bash script is a text file containing shell commands. Bash reads it line by line, expands variables and substitutions, and runs each command in order. Good scripts are small, explicit, and defensive.

## 1. Topic and Purpose

Scripts turn repeated manual steps into a reproducible procedure. In a security lab, scripts can collect system facts, parse synthetic logs, or check configuration. This sheet covers the language features needed for those tasks: shebangs, variables, quoting, conditionals, loops, functions, arrays, exit codes, error handling, and debugging.

The focus is on safe local-lab automation. Scripts must not contain hardcoded secrets, must not target unauthorized systems, and must label all output as illustrative when it was not executed. For larger applications use Python; for cross-platform Windows automation use [[PowerShell-Cheat-Sheet]].

> [!note]+ Testing label
>
> All scripts in this sheet are shown as `NOT_TESTED` in this environment. Read them as templates to adapt and test in a lab.

## 2. Prerequisites

- A Linux lab host with Bash 5.x.
- A text editor and a scratch directory.
- Familiarity with [[Linux-Commands-Cheat-Sheet]].
- Understanding of file execution permission from [[File-Permissions-Cheat-Sheet]].

## 3. Command Summary

| Construct | Purpose | Basic form |
|---|---|---|
| Shebang | Select the interpreter | `#!/usr/bin/env bash` |
| Variable | Store a value | `name="value"` |
| Read input | Prompt or read a line | `read -r answer` |
| `if` | Conditional branch | `if [ "$x" = "y" ]; then ... fi` |
| `case` | Multi-way branch | `case "$x" in pattern) ... ;; esac` |
| `for` | Iterate over a list | `for item in a b; do ... done` |
| `while` | Loop while a condition holds | `while read -r line; do ... done` |
| Function | Reuse code | `myfunc() { ...; }` |
| Array | Store a list | `items=(one two)` |
| `set -euo pipefail` | Strict error handling | Near the top of a script |
| `trap` | Clean up on exit | `trap cleanup EXIT` |
| `bash -x` | Debug a script | `bash -x script.sh` |
| `exit` | Return a status | `exit 1` |

## 4. Syntax and Parameters

### Shebang and execution

The first line tells the kernel which interpreter to use. `#!/usr/bin/env bash` finds Bash through `PATH` and is more portable than a fixed path. Save the file, make it executable, then run it.

```bash
chmod +x lab-script.sh
./lab-script.sh
```

Running `bash lab-script.sh` does not require execute permission but ignores the shebang.

### Variables and quoting

Assignment has no spaces around `=`. Variable expansion uses `$name` or `${name}`. Double quotes preserve spaces and allow expansion. Single quotes prevent expansion. Always quote variables that may contain spaces or empty values.

```bash
LAB_NET="192.168.56.0/24"
echo "Network: ${LAB_NET}"
echo 'This is literal: $LAB_NET'
```

Missing quotes are a common source of bugs and of word-splitting problems.

### Command substitution and arithmetic

`$(command)` captures the output of a command. `$((expression))` evaluates integer arithmetic. Command substitution strips trailing newlines.

```bash
COUNT=$(grep -c "denied" lab.log)
NEXT=$((COUNT + 1))
```

### Conditionals

The `test` command is written with single brackets, and Bash also provides a double-bracket form that supports pattern matching. Common tests are `-f` for a regular file, `-d` for a directory, `-z` for an empty string, and `-n` for a non-empty string. Numeric comparisons use `-eq`, `-ne`, `-lt`, `-le`, `-gt`, and `-ge`. String comparisons use `=` and `!=`.

```bash
if [ -f "lab.log" ]; then
  echo "Log exists"
else
  echo "Log missing"
fi
```

Always leave spaces inside the brackets. `[ -f "file" ]` is valid; `[-f "file"]` is not.

### Loops

A `for` loop iterates over a list. A `while` loop is useful for reading files line by line with `read -r`, where `-r` prevents backslash interpretation.

```bash
for port in 22 80 443; do
  echo "Checking port ${port}"
done

while IFS= read -r line; do
  echo "Line: ${line}"
done < lab.log
```

Setting `IFS=` before `read` preserves leading and trailing whitespace.

### Functions and arrays

A function groups commands under a name. `local` limits a variable to the function. Arrays hold multiple values; `${arr[@]}` expands all elements, and `${#arr[@]}` gives the count.

```bash
report() {
  local target="$1"
  echo "Target: ${target}"
}

targets=(192.168.56.10 192.168.56.11)
for t in "${targets[@]}"; do
  report "$t"
done
```

### Exit codes and strict mode

Every command returns a status from 0 for success to 255 for failure. `$?` holds the last status. `set -e` exits on an unhandled error, `set -u` treats unset variables as errors, and `set -o pipefail` makes a pipeline fail if any stage fails. Together they are written `set -euo pipefail`.

```bash
set -euo pipefail
grep -q "denied" lab.log
echo "Found denied entries"
```

With `set -e`, a failed `grep` stops the script. Use `|| true` deliberately when failure is acceptable.

### Traps and cleanup

`trap COMMAND EXIT` runs a command when the script exits. This is useful for removing temporary files.

```bash
TMP=$(mktemp)
trap 'rm -f "$TMP"' EXIT
echo "synthetic" > "$TMP"
```

### Debugging

`bash -n script.sh` checks syntax without running. `bash -x script.sh` prints each expanded command. `set -v` prints input lines as they are read.

```bash
bash -n lab-script.sh
bash -x lab-script.sh
```

## 5. Practical Examples

### Example 1 — Summarize a synthetic log

```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_FILE="${1:-lab.log}"

if [ ! -f "$LOG_FILE" ]; then
  echo "Missing file: $LOG_FILE" >&2
  exit 1
fi

total=$(wc -l < "$LOG_FILE")
denied=$(grep -ci "denied" "$LOG_FILE" || true)

echo "Total lines: ${total}"
echo "Denied lines: ${denied}"
```

Purpose: count lines and denied events. Prerequisites: Bash and a log file. Dependencies: none. Installation: save as `log-summary.sh`. Execution: `bash log-summary.sh lab.log`. Output format: two labelled lines. Error handling: missing file produces a message on standard error and status 1. Security: synthetic log only. Code validation: `NOT_TESTED`.

### Example 2 — Check a list of lab ports

```bash
#!/usr/bin/env bash
set -euo pipefail

HOST="192.168.56.10"
for port in 22 80 443; do
  if timeout 1 bash -c "</dev/tcp/${HOST}/${port}" 2>/dev/null; then
    echo "port ${port}: reachable"
  else
    echo "port ${port}: not reachable"
  fi
done
```

This uses Bash's `/dev/tcp` feature for a lab check. It is a teaching example, not a scanner. Use [[Nmap-Cheat-Sheet]] for structured discovery.

### Example 3 — Safe backup with timestamp

```bash
#!/usr/bin/env bash
set -euo pipefail

FILE="${1:?usage: backup.sh FILE}"
STAMP=$(date +%Y%m%d-%H%M%S)
cp -p "$FILE" "${FILE}.${STAMP}.bak"
echo "Backed up to ${FILE}.${STAMP}.bak"
```

`${1:?message}` fails if no argument is supplied. `cp -p` preserves mode and timestamps.

### Example 4 — Read configuration safely

```bash
#!/usr/bin/env bash
set -euo pipefail

while IFS='=' read -r key value; do
  [ -z "$key" ] && continue
  echo "Key: ${key} Value: ${value}"
done < lab.conf
```

The loop skips empty lines. It does not evaluate the file, which is important when configuration is untrusted data.

## 6. Output Format

Illustrative output from Example 1:

```text
Total lines: 142
Denied lines: 7
```

Illustrative debug output from `bash -x`:

```text
+ LOG_FILE=lab.log
+ [ -f lab.log ]
+ ++ wc -l
+ total=142
```

The leading `+` marks expanded commands. All values are synthetic and were not generated here.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `command not found` on a script | No execute permission or missing shebang | Run `bash script.sh` or add `chmod +x` |
| `unbound variable` | `set -u` with an unset variable | Provide a default with `${name:-}` |
| Script exits silently | `set -e` stopped on a failed command | Inspect with `bash -x` and handle expected failures |
| `syntax error near unexpected token` | Missing `fi`, `done`, or quote | Run `bash -n` to locate the line |
| Wrong word splitting | Unquoted variable | Wrap expansions in double quotes |
| Empty loop | Wrong `IFS` or missing input redirect | Check the `done < file` clause |
| Permission denied on output | Directory not writable | Choose a writable lab path |
| CRLF errors | Windows line endings | Convert the file to Unix line endings |

## 8. Troubleshooting

1. Run `bash -n script.sh` for syntax errors.
2. Run `bash -x script.sh` and read the expanded commands.
3. Print variables with `echo` before using them.
4. Quote every expansion that may contain spaces.
5. Test with a small synthetic input file.
6. Check exit codes with `echo $?` after each stage.
7. Remove `set -e` temporarily while debugging, then restore it.
8. Record the script version and test data in the lab notes.

## 9. Security Considerations

- Never `eval` untrusted input. It executes data as code.
- Quote variables to avoid word splitting and glob expansion.
- Do not hardcode passwords, tokens, or keys. Use environment variables in a real deployment.
- Validate input paths before reading or deleting files.
- Use `mktemp` for temporary files and a trap to remove them.
- Avoid running scripts as root unless required, and drop privileges where possible.
- Do not write scripts that scan or connect to systems outside the authorized lab.
- Treat log content as untrusted data; display it, never execute it.
- Keep scripts in version control with synthetic examples only.

## 10. Related Notes

- [[Linux-Commands-Cheat-Sheet]] — the commands used inside scripts.
- [[File-Permissions-Cheat-Sheet]] — execute permission and safe file modes.
- [[Linux-Logs-Cheat-Sheet]] — log sources for parsing scripts.
- [[PowerShell-Cheat-Sheet]] — Windows automation comparison.
- `Cheat-Sheets/Bash-System-Inventory-Script.md` — a larger local-lab script in this folder.

## 11. Additional Language Details

A final practical rule concerns idempotence. A lab script should produce the same result when it is run twice. Creating a directory with `mkdir -p` is idempotent; adding a line to a file with `>>` is not. Check whether the change already exists before applying it. This habit makes a script safe to rerun after a partial failure and reduces the need for manual cleanup during an exercise.

Parameter expansion makes scripts concise. `${name:-default}` supplies a default when a variable is unset or empty. `${name:?message}` fails with a message when no value is supplied. `${#name}` gives the length of a string, and `${name#pattern}` removes the shortest matching prefix. These forms reduce the need for long conditional blocks.

Here-documents feed multi-line text into a command. The form `cat <<'EOF'` uses a quoted delimiter so that the body is not expanded. Removing the quotes enables variable expansion. Here-strings, written `<<< "text"`, are a compact single-line form.

```bash
cat <<'EOF' > lab-note.txt
Synthetic lab note
No expansion occurs here
EOF
```

Exit codes are the interface between scripts and their callers. A `0` status means success; any other value signals a specific failure. Use `exit 0` on success and `exit 1` or another small integer on failure. Callers can test the result with `if command; then ... else ... fi` without inspecting `$?` explicitly.

Functions can return values through standard output and status through `return`. A function that prints data and also returns a status is easy to compose with command substitution. Keep functions short and give them one job. Use `local` for every variable inside a function to avoid modifying the global namespace.

A safe-script checklist: use `set -euo pipefail`, quote all expansions, validate input paths, use `mktemp` for temporary files, add an EXIT trap, avoid `eval`, and test with synthetic data. Run `bash -n` and `bash -x` before using a script on a lab system. These habits prevent most common scripting failures.

## References

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/) — Free Software Foundation. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Bash manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/) — Free Software Foundation. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [ShellCheck documentation](https://www.shellcheck.net/) — ShellCheck project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Linux man-pages project index](https://man7.org/linux/man-pages/) — Michael Kerrisk. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
