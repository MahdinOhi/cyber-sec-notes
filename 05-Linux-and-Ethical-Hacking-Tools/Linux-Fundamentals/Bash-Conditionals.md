---
title: Bash Conditionals
aliases:
  - Bash if Statements
  - Bash test and case
tags:
  - bash
  - scripting
  - conditionals
  - logic
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Conditionals

> [!info]+ Key idea
> Every Bash conditional is a decision based on a command's exit status. The `if`, `[[ ]]`, and `case` constructs do not compare values themselves; they run a test and branch on whether that test returned success, which is why understanding exit status is essential.

## 1. Fundamentals: decisions from exit statuses

A script becomes useful when it can make decisions. Bash has no boolean data type. Instead, every command produces an exit status (a small integer) when it finishes. A status of zero means success; any non-zero value means failure. Conditionals examine that status and choose which branch of code to run.

The simplest conditional is:

```bash
if [[ -f "$file" ]]; then
    printf '%s exists\n' "$file"
else
    printf '%s is missing\n' "$file"
fi
```

The `[[ ... ]]` construct is a test command. It returns status 0 when the condition is true and 1 when false. The `then` block runs on true; the `else` block runs on false. `fi` closes the structure, and forgetting it is a syntax error.

An `elif` branch tests another condition when the first is false:

```bash
if [[ "$level" == "high" ]]; then
    severity=3
elif [[ "$level" == "medium" ]]; then
    severity=2
else
    severity=1
fi
```

Only the first matching branch runs. Conditional chains are evaluated top to bottom, so put the most common or most specific case first.

The `case` statement is clearer than a long chain when comparing one value against many patterns:

```bash
case "$action" in
    start)
        start_service
        ;;
    stop)
        stop_service
        ;;
    *)
        printf 'Unknown action: %s\n' "$action" >&2
        exit 1
        ;;
esac
```

Each pattern ends with `)` and each branch ends with `;;`. The `*` pattern is the catch-all. `esac` closes the statement. `case` performs pattern matching, so wildcards such as `*.log` work without quoting the whole pattern.

## 2. The three test forms

Bash offers three ways to express a condition, and choosing the right one prevents subtle bugs.

| Form | Syntax | Best for |
|---|---|---|
| `test` | `test -f "$file"` | POSIX portability |
| `[[ ]]` | `[[ -f "$file" ]]` | Bash scripts: no word splitting, pattern matching |
| `(( ))` | `(( count > 5 ))` | Arithmetic comparisons |

The older `test` command is also written as `[ ... ]`. It is an ordinary command, so its arguments are subject to word splitting and pathname expansion. An unquoted variable in `[ ... ]` can produce "too many arguments" errors. The `[[ ... ]]` form is a shell keyword, not a command, so Bash parses it specially and does not split or glob its contents. Use `[[ ]]` in Bash scripts.

The `(( ... ))` form evaluates arithmetic. Inside it, variable names are used without dollar signs and comparison operators have their mathematical meaning: `<`, `>`, `<=`, `>=`, `==`, and `!=`. Using `-gt` or `-lt` inside `(( ))` is a syntax error; those operators belong to `test` and `[[ ]]`.

> [!tip]+ Short-circuit operators
> `&&` runs the right-hand command only if the left succeeded; `||` runs the right-hand command only if the left failed. These are used for compact checks such as `[[ -d "$dir" ]] || mkdir -p "$dir"`. Under strict mode, be careful with a bare `command || true`, because it deliberately hides a failure.

## 3. Operators you will use in auditing

File tests answer questions about the filesystem:

| Operator | Meaning |
|---|---|
| `-e path` | Path exists |
| `-f path` | Path exists and is a regular file |
| `-d path` | Path exists and is a directory |
| `-r path` | Path is readable by the current user |
| `-w path` | Path is writable by the current user |
| `-x path` | Path is executable by the current user, or directory is searchable |
| `-L path` | Path is a symbolic link |
| `-s path` | File exists and is not empty |
| `path1 -nt path2` | path1 is newer than path2 |

String tests answer questions about text: `-z string` is true when the string is empty, `-n string` is true when it is non-empty, `==` tests equality, `!=` tests inequality, and `<` compares lexicographically. Inside `[[ ]]`, the right side of `==` can be a pattern, as in `"$name" == *.log`.

Numeric tests use different symbols: `-eq` equal, `-ne` not equal, `-lt` less than, `-le` less or equal, `-gt` greater than, and `-ge` greater or equal. These work in `[[ ]]` and `test` but not in `(( ))`.

## 4. Technical internals: why `[[ ]]` is different

When Bash encounters `[[`, the parser treats everything up to `]]` as a compound command with special grammar. Variable expansion still happens, but word splitting and pathname expansion do not. This means `[[ $var == "a b" ]]` compares against one string with a space and never tries to expand `*` into filenames.

The `[[ ]]` construct also supports regular expression matching with `=~`. The right-hand side is a POSIX extended regular expression. Captured groups are stored in the `BASH_REMATCH` array. For example:

```bash
if [[ "$line" =~ ^([0-9]+):([a-z]+)$ ]]; then
    printf 'value=%s label=%s\n' "${BASH_REMATCH[1]}" "${BASH_REMATCH[2]}"
fi
```

Regular expressions are powerful but hard to read in shell scripts. For complex parsing, use `awk` or Python instead, as discussed in [[Bash-Pipes]].

An `if` statement always runs a command in the condition position. That command can be any command, not only a test. This is why `if grep -q "error" "$log"; then` works: `grep -q` returns status 0 when a match is found. The `-q` flag makes grep quiet, which is what you want in a condition.

## 5. Security analysis

Conditionals have three important security concerns.

First, file tests have a time-of-check to time-of-use problem, abbreviated TOCTOU. A script that tests `[[ -w "$file" ]]` and then writes to the file leaves a gap between the test and the write. An attacker with access to the directory can replace the file with a symbolic link in that gap. The robust approach is to perform the operation and handle failure, rather than relying on a prior check, or to use atomic operations such as `mktemp` described in [[Bash-File-Handling]].

Second, test results reflect the current user's privileges. A script run as root sees `-w` as true for almost every file, so a permission audit based on `-w` gives misleading results. Audits should inspect permission bits directly with `stat` or `find -perm`, as the script below does.

Third, symbolic links can redirect a conditional. A check on `-f "$path"` follows symbolic links by default. If the path points to a sensitive file elsewhere, the check may pass while the actual target is unexpected. Use `-L` to detect links and consider `find -type l` when auditing.

> [!warning]+ Authorized lab only
> The permission audit below is read-only. Run it on a system you own or are explicitly authorized to audit, such as a lab VM. Never use the findings to modify systems you do not control, and never treat an unquoted path from an untrusted user as a valid target.

## 6. Practical: a file permission auditing script

This script inspects a directory tree and reports files with permissions that commonly indicate a misconfiguration: world-writable files, files with the SUID bit, and files with the SGID bit. SUID (set user ID) makes a program run with the privileges of its owner; SGID (set group ID) does the same for the group. Both can create privilege escalation opportunities when set on unexpected files.

```bash
#!/usr/bin/env bash
# permission_audit.sh - report risky permission bits in a directory tree
# Version 1.0 - 2026-11-25
# Usage: ./permission_audit.sh [directory]
# Read-only audit. Run only on systems you are authorized to audit.

set -euo pipefail

AUDIT_ROOT="${1:-.}"
FIND_CMD="$(command -v find)"
STAT_CMD="$(command -v stat)"

if [[ ! -d "$AUDIT_ROOT" ]]; then
    printf 'Error: not a directory: %s\n' "$AUDIT_ROOT" >&2
    exit 1
fi

report_world_writable() {
    printf '\n[World-writable files]\n'
    local path
    while IFS= read -r -d '' path; do
        if [[ -f "$path" && ! -L "$path" ]]; then
            printf '%s | %s\n' "$("$STAT_CMD" -c '%A %U:%G' "$path")" "$path"
        fi
    done < <("$FIND_CMD" "$AUDIT_ROOT" -xdev -perm -o+w -print0)
}

report_suid_sgid() {
    printf '\n[SUID or SGID files]\n'
    local path
    while IFS= read -r -d '' path; do
        if [[ -f "$path" ]]; then
            printf '%s | %s\n' "$("$STAT_CMD" -c '%A %U:%G' "$path")" "$path"
        fi
    done < <("$FIND_CMD" "$AUDIT_ROOT" -xdev \( -perm -u+s -o -perm -g+s \) -print0)
}

main() {
    printf '=== Permission audit: %s ===\n' "$AUDIT_ROOT"
    printf 'Generated: %s\n' "$(date '+%Y-%m-%d %H:%M:%S %Z')"
    report_world_writable
    report_suid_sgid
    printf '\n=== End of audit ===\n'
}

main "$@"
exit 0
```

### 6.1 Line-by-line explanation

Lines 7 and 8 resolve `find` and `stat` to absolute paths once, so later calls do not depend on PATH. Line 9 sets the audit root to the first argument or the current directory.

Lines 11 to 14 validate the target. `[[ ! -d "$AUDIT_ROOT" ]]` is true when the path is not a directory. The error message goes to standard error using `>&2`, and the script exits with status 1 to signal failure. Input validation is developed further in [[Bash-Arguments]].

Lines 16 to 25 define `report_world_writable`. Line 18 declares `path` as local. Line 19 reads paths from a process substitution, described below. The `read -d ''` option sets the delimiter to the NUL character (represented by an empty string), so filenames containing newlines are handled correctly. Line 20 checks that the path is a regular file and not a symbolic link using `-f` and negated `-L`. Line 21 prints the permission string and owner from `stat -c '%A %U:%G'`, where `%A` is the human-readable permission string, `%U` is the owner name, and `%G` is the group name.

The process substitution `< <(find ...)` runs `find` in a subshell and presents its output as a file to read. The flags used are: `-xdev` to stay on one filesystem and avoid entering mounted partitions, `-perm -o+w` to match files with the world-write bit set, and `-print0` to terminate each path with a NUL character instead of a newline. The `find` command never sees an unquoted filename.

Lines 27 to 36 define `report_suid_sgid`. The `find` expression `\( -perm -u+s -o -perm -g+s \)` matches files with either the SUID or SGID bit. The backslashes escape the parentheses so Bash passes them to `find` as grouping operators. The `-o` is a logical OR understood by `find`, not by Bash.

Lines 38 to 44 define `main`, which prints a header, calls both report functions, and prints a footer. Lines 46 and 47 call `main` and exit successfully.

### 6.2 Illustrative output

This output is illustrative from a lab VM. Your results will differ.

```text
=== Permission audit: /home/labuser ===
Generated: 2026-11-25 10:02:11 UTC

[World-writable files]
-rw-rw-rw- labuser:labuser | /home/labuser/notes.txt

[SUID or SGID files]
-rwsr-xr-x root:root | /home/labuser/backup_tool
-rwxr-sr-x root:staff | /home/labuser/shared/helper

=== End of audit ===
```

### 6.3 Detection, remediation, and limitations

Detection is the report itself. To remediate a world-writable file in a lab, remove the bit with `chmod o-w /path/to/file`. To remediate an unexpected SUID file, remove the bit with `chmod u-s /path/to/file` after confirming the file is not a legitimate system utility. Never remove SUID from standard utilities such as `sudo` or `passwd`.

The script has known limits. It only inspects one filesystem because of `-xdev`. It reports permission bits but does not evaluate ACLs (access control lists), which can grant additional access. It cannot tell whether a SUID binary is legitimate; that requires comparing against a package database or a known-good baseline. File integrity checking, which addresses this, is covered in [[Bash-IO]].

## 7. Advanced practice

The `select` construct builds a simple text menu from a list:

```bash
select choice in audit clean quit; do
    case "$choice" in
        audit) run_audit; break ;;
        clean) clean_reports; break ;;
        quit) break ;;
        *) printf 'Invalid selection\n' >&2 ;;
    esac
done
```

`select` prints each item with a number and sets `choice` to the selected text. It is useful for interactive lab tools but should not be used in non-interactive cron jobs, where no user is present to answer.

Conditional expressions can be combined with `&&` and `||` inside `[[ ]]`, and grouped with parentheses. For example, `[[ -f "$f" && ( -r "$f" || -x "$f" ) ]]` checks a file that is either readable or executable. Parentheses inside `[[ ]]` do not need backslash escaping because the construct is parsed specially.

For portability to POSIX `sh`, replace `[[ ]]` with `[ ]` and quote every expansion. Replace `(( ))` with `$(( ))` followed by a comparison such as `[ "$count" -gt 5 ]`. Lose the `=~` operator, which is Bash-specific.

## 8. Common mistakes

Using `[ $var = "value" ]` without quotes breaks when the variable is empty or contains a space. Use `[[ "$var" == "value" ]]`.

Using `=` where `==` is expected works in `[[ ]]` but not consistently in all contexts; prefer `==` for string comparison in Bash.

Comparing numbers as strings produces wrong answers: `[[ "10" < "2" ]]` is true because string comparison is lexicographic. Use `-lt` or `(( 10 < 2 ))` for numeric comparison.

Forgetting `then` after `if` or `fi` at the end produces a syntax error. Running `bash -n script.sh` catches these before execution, as described in [[Bash-Debugging]].

Assuming `-x` means "is executable program" is wrong. For a directory, `-x` means you can search it. For a file, it means the execute bit is set for the current user, which is not the same as the file being a runnable binary.

## 9. Worked example: a guarded backup script

This short script shows how conditionals combine file tests, string tests, and command statuses into a decision chain. It is complete and runnable on a lab host.

```bash
#!/usr/bin/env bash
# guarded_backup.sh - copy one file into a lab backup directory
# Version 1.0 - 2026-11-25
# Usage: ./guarded_backup.sh SOURCE
# Writes only under /var/tmp/lab_backups.

set -euo pipefail

SRC="${1:?usage: guarded_backup.sh SOURCE}"
DEST_DIR="/var/tmp/lab_backups"

if [[ ! -f "$SRC" ]]; then
    printf 'Error: source is not a regular file: %s\n' "$SRC" >&2
    exit 2
fi
if [[ -L "$SRC" ]]; then
    printf 'Error: refusing symbolic link: %s\n' "$SRC" >&2
    exit 2
fi
if [[ ! -r "$SRC" ]]; then
    printf 'Error: source is not readable: %s\n' "$SRC" >&2
    exit 3
fi

if [[ ! -d "$DEST_DIR" ]]; then
    mkdir -p -- "$DEST_DIR"
fi

dest="$DEST_DIR/$(basename -- "$SRC")"
if [[ -e "$dest" ]]; then
    printf 'Error: destination already exists: %s\n' "$dest" >&2
    exit 4
fi

if cp -- "$SRC" "$dest"; then
    printf 'Backup created: %s\n' "$dest"
else
    printf 'Error: copy failed\n' >&2
    exit 5
fi
exit 0
```

Line 8 requires a source argument. Lines 10 to 12 test that the source is a regular file; `-f` follows symbolic links, so line 14 separately rejects a link with `-L`. Line 19 checks readability. Lines 24 and 25 create the destination directory if absent, using `--` with `mkdir`. Line 27 builds the destination name from the source basename. Lines 28 to 31 refuse to overwrite an existing file, which prevents silent data loss. Lines 33 to 37 treat the copy command's status as the decision, producing a clear success or failure message.

Note that the checks and the copy are separate operations. An attacker who can modify the directory between the check and the copy could still create a race, which is the TOCTOU limitation described in section 5. For sensitive work, use `mktemp` in the destination directory and atomic rename as shown in [[Bash-File-Handling]].

## References

- [GNU Bash Manual, "Conditional Constructs"](https://www.gnu.org/software/bash/manual/bash.html#Conditional-Constructs) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "Bash Conditional Expressions"](https://www.gnu.org/software/bash/manual/bash.html#Bash-Conditional-Expressions) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`test(1)` man page](https://man7.org/linux/man-pages/man1/test.1.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`find(1)` man page](https://man7.org/linux/man-pages/man1/find.1.html) - GNU Findutils, current. Accessed 2026-11-25.
- [`stat(1)` man page](https://man7.org/linux/man-pages/man1/stat.1.html) - GNU Coreutils, current. Accessed 2026-11-25.
- [MITRE ATT&CK, "SUID and SGID" technique context](https://attack.mitre.org/techniques/T1548/) - The MITRE Corporation, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2166: Prefer [ p ] && [ q ]"](https://www.shellcheck.net/wiki/SC2166) - ShellCheck contributors, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Conditional Branches"](https://tldp.org/LDP/abs/html/branching.html) - Mendel Cooper, current. Accessed 2026-11-25.
