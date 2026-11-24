---
title: Bash Functions
aliases:
  - Shell Functions
  - Bash main Function
tags:
  - bash
  - scripting
  - functions
  - modularity
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Functions

> [!info]+ Key idea
> A Bash function is a named block of code that behaves like a command. Functions turn a long script into small testable units, and a guarded `main` function ensures the script does nothing unintended when it is read by another script.

## 1. Fundamentals: why functions exist

A script that performs several related tasks becomes hard to read when every step is written at the top level. A function groups the steps for one task under a name, so the main body of the script reads like a table of contents. Functions can be called many times with different arguments, which removes duplication.

A function is defined with a name followed by parentheses:

```bash
log_info() {
    printf '[INFO] %s\n' "$1"
}
```

Calling it is the same as calling a command: `log_info "scan complete"`. Inside the function, `$1` is the first argument, `$2` the second, and so on, exactly as in a script. The positional parameters inside a function are local to that function; when it returns, the caller's positional parameters are restored. Arguments are covered in [[Bash-Arguments]].

An alternative syntax uses the `function` keyword: `function log_info { ... }`. Both forms work in Bash. The parentheses form is more portable and is used throughout this domain.

Functions return an exit status, not a value. The status is that of the last command in the function, or the value given to `return`:

```bash
is_root() {
    [[ "$(id -u)" -eq 0 ]]
}
```

This function returns 0 when the effective user ID is zero and 1 otherwise. It is used in a condition with `if is_root; then`. To return data, a function prints to standard output and the caller captures it with command substitution. This convention is used in the script below.

## 2. Local variables and scope

Variables assigned inside a function are global by default. Two functions can therefore overwrite each other's values, producing bugs that are difficult to trace. Declare variables with `local`:

```bash
normalise_path() {
    local path="$1"
    printf '%s\n' "${path%/}"
}
```

`local` creates a variable visible only in the function and any functions it calls. Under strict mode, using a variable before declaring it locally is an error if it was never set globally. Make it a habit to declare every working variable with `local` as the first lines of a function.

Functions can also declare local arrays with `local -a items=()` and local associative arrays with `local -A counts=()`. Arrays are covered in [[Bash-Arrays]].

The `return` statement ends a function immediately. It accepts a numeric status from 0 to 255. Using `return` with a string, as in `return "error"`, is an error. To signal several failure modes, print a message to standard error and use distinct status codes; [[Bash-Exit-Status]] explains how callers interpret them.

## 3. Technical internals: functions in the shell process

Bash functions execute in the current shell process, unlike external commands. This has several consequences.

A function can change the shell's state. It can `cd` to a different directory, set shell options, and define variables that persist after it returns. An external command cannot do any of these things because it runs in a separate process. This is why a function that calls `cd` changes the working directory of the script, while a script that calls `cd` as a separate executable does not affect its parent.

Because functions run in the same process, they are fast. There is no fork and no program load. A loop that calls a function thousands of times is much faster than one that launches an external program each time.

Recursion is possible but limited. Bash has no tail-call optimisation, so deep recursion consumes stack space. Use recursion only for genuinely recursive data such as a directory tree, and prefer `find` for filesystem traversal.

Functions are scoped to the shell that defines them. A script that sources another script gains access to its functions. This is how shell libraries work. A library file contains only function definitions and ends with a zero status so `source` succeeds.

## 4. The main guard

A script can be executed directly or sourced by another script. When sourced, its top-level commands run in the caller's shell, which can change directories, define variables, or print output unexpectedly. The main guard prevents this:

```bash
main() {
    printf 'work happens here\n'
}

if [[ "${BASH_SOURCE[0]}" == "$0" ]]; then
    main "$@"
    exit 0
fi
```

`BASH_SOURCE[0]` is the path of the file currently being executed or sourced. `$0` is the name of the shell or script that was invoked. When the file is run directly, they match. When it is sourced, `BASH_SOURCE[0]` is the sourced file and `$0` is the caller, so they differ and the guard is false. This allows the same file to act as both a runnable script and a library of functions.

> [!important]+ The guard and strict mode
> Put the `exit 0` inside the guard, not after it. If the file is sourced, `exit` would terminate the caller's shell. With the form above, sourcing only defines functions and returns control safely.

## 5. Security analysis

Functions reduce risk when they centralise validation. If every command that writes a file passes through one function that checks the path and uses `mktemp`, a reviewer only needs to audit that one function. This is the main security argument for modular scripts.

Functions also introduce risks. A function that uses global variables can have its state changed by any other function, which an attacker who controls input may exploit. Use `local` consistently.

A function that prints data to standard output cannot easily signal errors without mixing them into the data. The convention is to send errors to standard error and reserve standard output for clean data. Callers can then capture output with `$(...)` and still see errors on the terminal. This separation is covered in [[Bash-IO]].

A function that accepts a command name and runs it with `eval` or unquoted expansion creates a command injection path. Never build commands from function arguments without validation. The safe pattern uses arrays of fixed commands with validated arguments, described in [[Secure-Shell-Scripting]].

> [!warning]+ Authorized lab only
> The network interface inspection script below reads local interface state. It is read-only. Run it on a host you own or are authorized to audit. Interface names and addresses are sensitive on production systems.

## 6. Practical: a network interface inspection script

This script lists network interfaces, their operational state, MAC addresses, and IPv4 addresses. It uses `ip`, part of the iproute2 package installed by default on Ubuntu 24.04 and Kali 2025.x. The older `ifconfig` command is deprecated and should not be used in new scripts.

```bash
#!/usr/bin/env bash
# interface_inventory.sh - report local network interface state
# Version 1.0 - 2026-11-25
# Usage: ./interface_inventory.sh
# Read-only. Run only on systems you are authorized to audit.

set -euo pipefail

IP_CMD="$(command -v ip)"

get_interfaces() {
    "$IP_CMD" -o link show | awk -F': ' '{print $2}' | cut -d'@' -f1
}

get_state() {
    local iface="$1"
    "$IP_CMD" -o link show dev "$iface" | awk -F'state ' '{print $2}' | awk '{print $1}'
}

get_mac() {
    local iface="$1"
    "$IP_CMD" -o link show dev "$iface" | awk '{for (i=1;i<=NF;i++) if ($i=="link/ether") print $(i+1)}'
}

get_ipv4() {
    local iface="$1"
    "$IP_CMD" -o -4 addr show dev "$iface" | awk '/inet / {print $2}'
}

main() {
    local iface state mac addr
    printf '%-12s %-12s %-18s %s\n' "INTERFACE" "STATE" "MAC" "IPv4"
    printf '%s\n' "-------------------------------------------------------------"

    while IFS= read -r iface; do
        [[ -n "$iface" ]] || continue
        state="$(get_state "$iface")"
        mac="$(get_mac "$iface")"
        addr="$(get_ipv4 "$iface")"
        printf '%-12s %-12s %-18s %s\n' \
            "$iface" "${state:-unknown}" "${mac:-none}" "${addr:-none}"
    done < <(get_interfaces)
}

if [[ "${BASH_SOURCE[0]}" == "$0" ]]; then
    main "$@"
    exit 0
fi
```

### 6.1 Line-by-line explanation

Line 7 enables strict mode. Line 9 resolves `ip` to an absolute path.

Lines 11 to 13 define `get_interfaces`. `ip -o link show` prints one line per interface with the `-o` (oneline) flag. The first `awk` splits on `: ` and prints field 2, which looks like `eth0@if2`. The `cut -d'@' -f1` removes the `@if2` suffix used for virtual interfaces, leaving the plain name.

Lines 15 to 19 define `get_state`. It takes one interface name as its argument. `ip -o link show dev "$iface"` restricts output to that device. The first `awk` splits after the word `state`, and the second extracts the first word of the remainder, such as `UP` or `DOWN`. The interface name is quoted in the command, which prevents word splitting.

Lines 21 to 25 define `get_mac`. The `awk` loop scans every field and, when it finds `link/ether`, prints the next field, which is the MAC address. Interfaces such as `lo` use `link/loopback` and produce no output, which is expected.

Lines 27 to 31 define `get_ipv4`. `ip -o -4 addr show dev "$iface"` prints IPv4 addresses only. The `awk` pattern `/inet /` selects lines containing the address record and prints field 2, which is the address in CIDR notation such as `192.168.56.10/24`.

Lines 33 to 49 define `main`. It prints headers, then reads interface names from a process substitution of `get_interfaces`. Line 40 uses `[[ -n "$iface" ]] || continue` to skip empty lines. Lines 41 to 43 capture each helper function's output into variables. Line 44 prints a row, using `${var:-default}` to substitute a readable label when a helper returned nothing.

Lines 51 to 54 are the main guard. The script runs `main` only when executed directly; when sourced, it only defines functions.

### 6.2 Illustrative output

This output is illustrative from a lab VM and will differ on your host.

```text
INTERFACE   STATE        MAC                 IPv4
-------------------------------------------------------------
lo          UNKNOWN      none                127.0.0.1/8
eth0        UP           08:00:27:4c:9a:11   192.168.56.10/24
```

### 6.3 Verification

Compare the interface list with `ip -br link show`. The names should match. State values may differ because the `state` field in `ip link` reports operational state such as `UP`, `DOWN`, or `UNKNOWN`, and loopback commonly shows `UNKNOWN`.

## 7. Advanced practice

Libraries are the natural extension of functions. Store common helpers such as `log_info`, `die`, and `require_root` in a file like `lib/common.sh`, then source it with `source "$(dirname "$0")/lib/common.sh"`. Use the main guard in the library so it never runs code on its own. Use `shellcheck source=lib/common.sh` directives to help the linter resolve functions, as described in [[Bash-Debugging]].

Functions can return multiple values through namerefs, introduced in Bash 4.3:

```bash
fill_stats() {
    local -n out_ref="$1"
    out_ref[count]=5
    out_ref[label]="hosts"
}
```

The caller passes the name of an associative array. This avoids subprocess overhead but couples the function to a caller-owned variable, so use it sparingly.

Testing functions in isolation is practical with a small harness that sources the script and calls one function with controlled input. For example, `source interface_inventory.sh` followed by `get_state lo` tests a single helper. This works because of the main guard.

## 8. Common mistakes

Forgetting `local` turns a helper variable into a global that another function can overwrite. Declare all working variables local as the first statement of every function.

Calling a function before it is defined works in Bash because the whole file is parsed before execution, but it confuses readers. Define functions above the code that calls them.

Using `return` to send data fails because `return` accepts only a numeric status. Print the data and capture it with command substitution instead.

Using `exit` inside a function terminates the entire script, which may be correct in a fatal helper such as `die` but wrong in a reusable library. Use `return 1` in library functions and let the caller decide.

Sourcing a script without a main guard runs its code unexpectedly. Always include the guard in scripts that may be reused.

## 9. Returning data from functions

Bash functions cannot return a string through `return`; that statement accepts only a numeric status. There are three ways to get data out of a function, and choosing the right one avoids fragile code.

The first way is command substitution. The function prints its result to standard output and the caller captures it:

```bash
basename_only() {
    local path="$1"
    printf '%s\n' "${path##*/}"
}
name="$(basename_only /var/log/auth.log)"
```

The trailing newline is removed by command substitution. Any diagnostic message must go to standard error or it will be captured along with the result, as explained in [[Bash-IO]].

The second way is a nameref, available in Bash 4.3 and later:

```bash
fill_stats() {
    local -n result="$1"
    result["count"]=5
    result["label"]="hosts"
}
declare -A stats
fill_stats stats
printf '%s %s\n' "${stats[label]}" "${stats[count]}"
```

The caller passes the name of a variable, not its value. Inside the function, `result` is an alias for that variable. This avoids the cost of a subshell but couples the function to a caller-owned name, so it should be used only when the performance benefit matters.

The third way is a global variable, which should be avoided. A function that writes to a global can have its result overwritten by any other function, producing bugs that are hard to trace. If a global is unavoidable, document it in the function's comment.

A function's status is the status of its last command unless `return` is used. This means a function with no explicit return implicitly reports success or failure based on its final statement:

```bash
is_listening() {
    ss -H -ltn | grep -q -- ":$1 "
}
if is_listening 22; then ...
```

The `grep -q` result becomes the function's result. Under strict mode, be aware that a function called in a condition has errexit disabled internally, as discussed in [[Bash-Error-Handling]]. Check critical operations inside the function explicitly.

### Testing functions in isolation

The main guard makes unit-style testing straightforward. Source the script, then call one function with controlled input:

```bash
source interface_inventory.sh
get_state lo
get_ipv4 eth0
```

Because sourcing does not call `main`, no full report is produced. This lets you verify one helper at a time before running the whole script. For a script that reads files, create small fixture files in a lab directory and pass those paths to the function.

## 10. Naming and documentation

A function name should describe an action and read like a command: `check_umask`, `write_header`, `collect_sockets`. Prefixes such as `_` for private helpers are a convention, not something Bash enforces. Choose one style and keep it consistent across a script so readers can tell helpers from the top-level entry points.

Document each function with one short comment above its definition stating what it does, what arguments it expects, and what it prints or returns. For example:

```bash
# get_mac IFACE - print the MAC address of IFACE, or nothing if absent
get_mac() { ... }
```

This is especially valuable for functions that return data through standard output, because the caller must know whether an empty result means "no value" or "failure". State that explicitly in the comment. Functions that exit on error, such as `die`, should be marked as such so a reader does not expect them to return.

## References

- [GNU Bash Manual, "Shell Functions"](https://www.gnu.org/software/bash/manual/bash.html#Shell-Functions) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "Shell Builtin Commands"](https://www.gnu.org/software/bash/manual/bash.html#Shell-Builtin-Commands) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`ip(8)` man page](https://man7.org/linux/man-pages/man8/ip.8.html) - iproute2 project, current. Accessed 2026-11-25.
- [`awk(1)` man page](https://man7.org/linux/man-pages/man1/awk.1.html) - GNU awk project, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Functions"](https://tldp.org/LDP/abs/html/functions.html) - Mendel Cooper, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2155: Declare and assign separately"](https://www.shellcheck.net/wiki/SC2155) - ShellCheck contributors, current. Accessed 2026-11-25.
- [Ubuntu 24.04 Documentation, "Network Configuration"](https://help.ubuntu.com/stable/ubuntu-help/net.html) - Canonical, 2024. Accessed 2026-11-25.
- [GNU Coreutils Manual, `cut` invocation](https://www.gnu.org/software/coreutils/manual/html_node/cut-invocation.html) - Free Software Foundation, current. Accessed 2026-11-25.
