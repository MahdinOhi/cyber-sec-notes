---
title: Bash Variables
aliases:
  - Shell Variables
  - Bash Parameter Expansion
tags:
  - bash
  - scripting
  - variables
  - quoting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Variables

> [!info]+ Key idea
> A Bash variable is a named slot that holds a string of text. Reading a variable correctly is more important than writing it, because an unquoted expansion can be split into several words or interpreted as a wildcard, which is a common source of both bugs and security flaws.

## 1. Fundamentals: variables and why they exist

A variable is a name that refers to a stored value. Scripts use variables to hold filenames, command output, counters, and configuration. Without variables, every value would have to be written literally in every command, and a script could not adapt to a different host or user.

Bash variables have no declared type by default. A variable can hold `42` in one line and a filename in the next. Bash stores everything as a string. When a command needs a number, Bash converts the string; when a command needs text, the string is used as-is. This simplicity is convenient but means you must validate values yourself, which is covered in [[Bash-Arguments]].

Assignment uses an equals sign with no spaces around it:

```bash
account="alice"
count=10
```

A space around the equals sign changes the meaning. Writing `account = "alice"` is parsed as a command named `account` with two arguments, and it fails. This is a frequent beginner mistake.

Reading a variable is called expansion. You expand a variable by prefixing its name with a dollar sign:

```bash
printf 'User: %s\n' "$account"
```

The braces in `${account}` are optional for simple names but required when the name is followed by more text, such as `"${account}_backup"`. Braces also unlock the transformation features described later.

## 2. Categories of variables

Bash has several categories of variables, distinguished by scope and visibility.

| Category | Created by | Visible to |
|---|---|---|
| Shell variable | `name=value` in the script | The current shell only |
| Environment variable | `export name=value` | The shell and every child process |
| Local variable | `local name=value` inside a function | That function and its callees |
| Readonly variable | `readonly name=value` | The shell, but cannot be reassigned |

Environment variables are how configuration reaches child processes. When Bash starts an external command, it passes a copy of all exported variables to that process. The PATH variable is an environment variable that lists directories to search for commands. The HOME variable names the current user's home directory. A script can read these with `$PATH` and `$HOME`.

To make a shell variable available to children, export it:

```bash
export AUDIT_DIR="/var/tmp/audit"
```

To create a variable that cannot be accidentally changed, mark it readonly:

```bash
readonly REPORT_VERSION="1.0"
```

A later assignment to `REPORT_VERSION` produces an error. Under strict mode, a failed assignment to a readonly variable can stop the script, which is usually what you want for constants.

Local variables are essential inside functions. Without `local`, a variable assigned inside a function is visible everywhere in the script, so two functions can overwrite each other's values. Functions are the subject of [[Bash-Functions]].

> [!important]+ `set -u` and empty variables
> Strict mode includes `nounset`, which treats an unset variable as an error. It does not treat an empty variable as an error. A variable set to `""` is defined and expands to nothing. To require a non-empty value, use `${name:?message}`, which fails with your message when the variable is unset or empty.

## 3. Technical internals: expansion and word splitting

To understand safe quoting you need to know the order in which Bash processes a command line. Bash performs several expansions in a fixed sequence.

1. Brace expansion creates strings from a pattern such as `{a,b}`.
2. Tilde expansion replaces `~` with the home directory.
3. Parameter expansion replaces `$name` with its value.
4. Command substitution replaces `$(command)` with the command's output.
5. Arithmetic expansion evaluates `$((expression))`.
6. Word splitting breaks the result into separate words using the characters in IFS (the internal field separator, normally space, tab, and newline).
7. Pathname expansion expands wildcards such as `*` and `?` into matching filenames.

Steps 6 and 7 are the dangerous ones. If a variable contains a filename with a space, word splitting turns one filename into two arguments. If a variable contains an asterisk, pathname expansion turns it into a list of files in the current directory. Quoting prevents both.

Double quotes suppress word splitting and pathname expansion but still allow parameter expansion and command substitution. Single quotes suppress all expansions. Compare these three commands:

```bash
name="two words"
printf '%s\n' "$name"    # one argument: two words
printf '%s\n' $name      # two arguments: two and words
printf '%s\n' '$name'    # literal text: $name
```

The first form is almost always the one you want. The second form is a bug unless you deliberately want splitting. The third form is for literal text such as a password pattern.

The special parameters `"$@"` and `"$*"` deserve attention. When double quoted, `"$@"` expands to one quoted argument per positional parameter, preserving spaces inside each one. `"$*"` expands to a single string with all parameters joined by the first character of IFS. Use `"$@"` to forward arguments safely, as shown in [[Bash-Arguments]].

Command substitution also has a quoting trap. The output of a command loses its trailing newlines, but internal newlines remain. When the result is unquoted, those newlines become word separators. Always quote command substitutions used as arguments: `"$(command)"`.

## 4. Security analysis: variables as an attack surface

Variables become dangerous when untrusted data flows into a command without quoting or validation. Three problems appear repeatedly.

First, word splitting can turn data into extra arguments. Consider a script that deletes a file named by a variable. If the variable is `"my file; rm -rf /"` and the command is unquoted, Bash splits it into words. The semicolon is not interpreted by the expansion itself, but an unquoted value passed to a command that later evaluates it can produce command injection (the execution of attacker-chosen commands). The safe form is `rm -- "$target"`, where `--` marks the end of options and the quoted variable stays one argument.

Second, pathname expansion can read unexpected files. A variable containing `*` in an unquoted argument expands to every file in the current directory. An audit script that counts "one file" could count hundreds.

Third, environment variables can be poisoned. A child process inherits exported variables, and many programs read variables such as `LD_PRELOAD` (a library that is loaded before all others) or `IFS`. If a script runs with elevated privileges and inherits a malicious `LD_PRELOAD`, the attacker's library runs inside that process. Defensive scripts sanitize the environment by setting a known PATH and unsetting dangerous variables before calling external tools. This is developed in [[Secure-Shell-Scripting]].

> [!warning]+ Authorization boundary
> The user inventory script below reads account information on the local host. Run it only on a system you own or are explicitly authorized to audit, such as a lab VM. Account names and home directories are sensitive information on a production system.

## 5. Practical: a user inventory script

This script reads `/etc/passwd`, which is the local account database, and produces a formatted inventory. It uses safe quoting throughout and demonstrates variables, parameter expansion, and command substitution. It runs on Ubuntu 24.04 and Kali 2025.x with no extra packages.

```bash
#!/usr/bin/env bash
# user_inventory.sh - list local accounts with UID, home directory and shell
# Version 1.0 - 2026-11-25
# Usage: ./user_inventory.sh [search_term]
# Only run on systems you own or are authorized to audit.

set -euo pipefail

PASSWD_FILE="/etc/passwd"
SEARCH_TERM="${1:-}"

print_header() {
    printf '%-20s %8s %-28s %-20s\n' "USER" "UID" "HOME" "SHELL"
    printf '%s\n' "----------------------------------------------------------------------------"
}

print_account() {
    local name="$1"
    local uid="$2"
    local home="$3"
    local shell="$4"
    printf '%-20s %8s %-28s %-20s\n' "$name" "$uid" "$home" "$shell"
}

main() {
    local line
    local name uid home shell
    local matches=0

    print_header
    while IFS=':' read -r name _ uid _ home shell; do
        if [[ -n "$SEARCH_TERM" && "$name" != *"$SEARCH_TERM"* ]]; then
            continue
        fi
        print_account "$name" "$uid" "$home" "$shell"
        matches=$((matches + 1))
    done < "$PASSWD_FILE"

    printf '\nTotal accounts listed: %d\n' "$matches"
    printf 'Generated: %s\n' "$(date '+%Y-%m-%d %H:%M:%S %Z')"
}

main "$@"
exit 0
```

### 5.1 Line-by-line explanation

Line 7 enables strict mode, so a missing passwd file or unset variable stops the script.

Line 9 sets a constant path to the account database. Line 10 assigns the first argument to `SEARCH_TERM`, using `${1:-}` as a default so an absent argument becomes an empty string rather than triggering `nounset`.

Lines 12 to 15 define `print_header`, which uses `printf` (a built-in that formats output) with `%-20s` and `%8s` width specifications to align columns. A negative width left-aligns text; a positive width right-aligns it.

Lines 17 to 24 define `print_account`. The four `local` declarations create function-scoped variables from the four arguments. `local` is mandatory here so repeated calls do not leak values. Line 23 prints one aligned row using the quoted variables.

Lines 26 to 42 define `main`. Lines 27 to 29 declare variables before use, including an integer counter `matches`. Line 31 prints the header.

Line 32 is the core loop. `while IFS=':' read -r name _ uid _ home shell` reads `/etc/passwd` one line at a time. `IFS=':'` sets the field separator to a colon for this single command, which matches the colon-delimited passwd format. `read -r` disables backslash interpretation so a backslash in an account field is kept literally. The fields of `/etc/passwd` are: name, password marker, UID, GID, home directory, and shell. The underscore `_` is used as a throwaway variable name for fields the script does not need (the password marker and GID). The redirection `< "$PASSWD_FILE"` attaches the file to standard input for the whole loop, so the loop does not run in a subshell and `matches` keeps its incremented value. Loops and redirection are explained in [[Bash-Loops]] and [[Bash-Redirection]].

Line 33 applies an optional filter. The test `[[ -n "$SEARCH_TERM" && "$name" != *"$SEARCH_TERM"* ]]` has two parts joined by `&&` (logical AND). `-n` asks whether the search term is non-empty. The pattern `*"$SEARCH_TERM"*` matches any account name containing the term; the asterisks are wildcards and the quoted variable is treated literally inside the pattern. If both conditions hold, `continue` skips this account. Conditionals are covered in [[Bash-Conditionals]].

Line 36 prints the account by calling `print_account` with four quoted arguments. Line 37 increments the counter using arithmetic expansion `$((matches + 1))`.

Lines 40 and 41 print a total and a timestamp. The `$(date ...)` command substitution inserts the current time. The format string `+%Y-%m-%d %H:%M:%S %Z` prints year, month, day, hour, minute, second, and timezone.

Lines 44 and 45 call `main` with all arguments and exit successfully.

### 5.2 Illustrative output

The following output is illustrative, produced on a lab VM. Real systems contain different accounts.

```text
USER                      UID HOME                         SHELL
----------------------------------------------------------------------------
root                        0 /root                         /bin/bash
daemon                      1 /usr/sbin                     /usr/sbin/nologin
bin                         2 /bin                          /usr/sbin/nologin
sys                         3 /dev                          /usr/sbin/nologin
alice                    1000 /home/alice                   /bin/bash

Total accounts listed: 5
Generated: 2026-11-25 09:21:44 UTC
```

Running `./user_inventory.sh alice` filters the output to accounts whose name contains `alice`.

### 5.3 Verification

Compare the script's count with the system's own account count using `wc -l /etc/passwd`. The two numbers should match when no search term is given. If they do not, check for a missing final newline in the passwd file, because `read` returns false on the last line if it lacks a newline and the loop body is skipped for that line.

## 6. Advanced practice

Bash parameter expansion can transform values without calling external commands, which is faster and avoids PATH issues. Common forms include `${var,,}` to lowercase a value, `${var^^}` to uppercase it, `${var#pattern}` to remove a prefix, `${var%pattern}` to remove a suffix, and `${var//old/new}` to replace text. These require Bash 4 or newer, which is present on Ubuntu 24.04 and Kali 2025.x.

Namerefs, introduced in Bash 4.3, let a variable refer to another variable by name:

```bash
declare -n ref="target"
ref="new value"
```

Assigning to `ref` changes `target`. Namerefs are useful for functions that must modify a caller's variable, but they make code harder to follow and are rarely necessary in audit scripts.

Associative arrays provide named keys instead of numeric indexes and are covered in [[Bash-Arrays]]. They are the right tool for counting occurrences, such as counting accounts per shell.

## 7. Common mistakes

The most common variable bug is forgetting quotes. A variable that works for a filename without spaces will fail for one with spaces. Quote every expansion unless you deliberately rely on splitting.

The second most common bug is using single quotes when expansion is intended. `'${HOME}'` prints the literal text, not the home directory.

A third mistake is exporting everything. Export only values a child process actually needs. Every exported variable becomes part of the environment of every command you run and can be observed by that process.

A fourth mistake is storing secrets in variables that get printed by debugging output. The `set -x` trace shows expanded variable values, so a script that traces a password assignment leaks it. Debugging is covered in [[Bash-Debugging]].

## 8. Parameter expansion reference

Bash can transform a variable's value without starting another process. This is faster than calling `sed` or `cut` and avoids the PATH dependency of external commands. The forms below work in Bash 4 and later, which includes Ubuntu 24.04 and Kali 2025.x.

| Form | Effect |
|---|---|
| `${var:-word}` | Use `word` when `var` is unset or empty |
| `${var:=word}` | Assign `word` to `var` when it is unset or empty |
| `${var:?message}` | Fail with `message` when `var` is unset or empty |
| `${var:+word}` | Use `word` when `var` is set and non-empty |
| `${#var}` | Length of the value in characters |
| `${var#pattern}` | Remove the shortest matching prefix |
| `${var##pattern}` | Remove the longest matching prefix |
| `${var%pattern}` | Remove the shortest matching suffix |
| `${var%%pattern}` | Remove the longest matching suffix |
| `${var/old/new}` | Replace the first match of `old` with `new` |
| `${var//old/new}` | Replace every match |
| `${var^}` | Uppercase the first character |
| `${var,}` | Lowercase the first character |
| `${var^^}` | Uppercase the whole value |
| `${var,,}` | Lowercase the whole value |

The default operators deserve careful attention because two of them have side effects. `${var:-word}` does not change `var`; it only supplies a temporary value for this expansion. `${var:=word}` assigns the value to `var`, so the change persists. The `:?` form is the one used for required arguments: it stops the script when the value is missing, which is a compact alternative to an explicit count check.

Prefix and suffix removal is useful for filenames. Given `file="/var/log/auth.log.1"`, the expression `${file##*/}` removes everything through the last slash and leaves `auth.log.1`. The double hash is important: `${file#*/}` removes only up to the first slash and leaves `log/auth.log.1`. Similarly, `${file%%.*}` removes the longest suffix beginning with a dot and leaves `/var/log/auth`, while `${file%.*}` removes only the last extension. These operations are used in [[Bash-Loops]] to extract identifiers from paths.

A worked example shows how the forms combine:

```bash
#!/usr/bin/env bash
set -euo pipefail
input="${1:?usage: script NAME}"
safe="${input,,}"
safe="${safe//[^a-z0-9_-]/_}"
printf 'original=%s normalised=%s length=%d\n' "$input" "$safe" "${#safe}"
```

Line 3 requires an argument. Line 4 lowercases it. Line 5 replaces every character that is not a lowercase letter, digit, underscore, or hyphen with an underscore. Line 6 prints the original, the normalised value, and its length. This is a simple normalisation step that reduces the risk of a crafted name reaching a command, although full validation is still required as discussed in [[Secure-Shell-Scripting]].

## References

- [GNU Bash Manual, "Shell Parameters" and "Shell Expansion"](https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameters) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "Quoting"](https://www.gnu.org/software/bash/manual/bash.html#Quoting) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [POSIX Shell Command Language, "Field Splitting"](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html#tag_18_06_05) - IEEE and The Open Group, IEEE Std 1003.1-2017, 2017. Accessed 2026-11-25.
- [`passwd(5)` man page](https://man7.org/linux/man-pages/man5/passwd.5.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`bash(1)` man page](https://man7.org/linux/man-pages/man1/bash.1.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2086: Double quote to prevent globbing and word splitting"](https://www.shellcheck.net/wiki/SC2086) - ShellCheck contributors, current. Accessed 2026-11-25.
- [OWASP, "Injection Prevention Cheat Sheet"](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html) - OWASP Foundation, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Variables"](https://tldp.org/LDP/abs/html/variables.html) - Mendel Cooper, current. Accessed 2026-11-25.
