---
title: Bash Arguments
aliases:
  - Positional Parameters
  - Bash getopts
tags:
  - bash
  - scripting
  - arguments
  - input-validation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Arguments

> [!info]+ Key idea
> Arguments are how callers pass data into a script. Because arguments are untrusted input, a safe script validates every one of them before use and quotes every expansion, so a crafted argument cannot become an extra option or a second command.

## 1. Fundamentals: positional parameters

When a script is invoked, Bash stores the words after the script name in positional parameters. `$1` is the first argument, `$2` the second, and so on. `$0` is the name of the script itself. The special parameter `$#` holds the number of arguments.

```bash
#!/usr/bin/env bash
printf 'script: %s\n' "$0"
printf 'first: %s\n' "$1"
printf 'count: %d\n' "$#"
```

Parameters above nine require braces: `${10}`. Without braces, `$10` is parsed as `$1` followed by a literal zero.

Two special expansions forward groups of arguments. `"$@"` expands to one quoted word per argument, preserving spaces inside each argument. `"$*"` expands to a single word joining all arguments with the first character of IFS. Use `"$@"` virtually always, especially when forwarding arguments to another command or function, as in [[Bash-Functions]].

Shifting removes the first positional parameter and moves the rest down:

```bash
while [[ $# -gt 0 ]]; do
    printf 'argument: %s\n' "$1"
    shift
done
```

After `shift`, the old `$2` becomes `$1`, and `$#` decreases by one. `shift 2` removes two arguments at a time.

## 2. Default values and required arguments

A script should decide what happens when an argument is missing. Four expansion forms cover the common cases:

| Form | Behaviour |
|---|---|
| `${1:-default}` | Use default when `$1` is unset or empty |
| `${1-default}` | Use default only when `$1` is unset |
| `${1:?message}` | Fail with message when `$1` is unset or empty |
| `${1+word}` | Expand to word when `$1` is set |

For an optional argument, `${1:-value}` is the right choice. For a required argument, `${1:?usage: script TARGET}` stops the script with a clear message. Under strict mode, referencing an absent `$1` already fails with "unbound variable", but the custom message is friendlier.

Checking the count explicitly is also common:

```bash
if [[ $# -ne 1 ]]; then
    printf 'Usage: %s TARGET\n' "$0" >&2
    exit 1
fi
```

The message goes to standard error (`>&2`) so it does not contaminate output that another program may parse. Usage errors should exit with status 1 or 2, as described in [[Bash-Exit-Status]].

## 3. Options with getopts

A script with several options should use `getopts`, a Bash built-in that parses short options systematically. It handles combined flags such as `-av` and options with values such as `-f file`.

```bash
while getopts "hv:f:" opt; do
    case "$opt" in
        h) show_help; exit 0 ;;
        v) verbose=1 ;;
        f) target_file="$OPTARG" ;;
        *) printf 'Usage: %s [-h] [-v] [-f FILE]\n' "$0" >&2; exit 2 ;;
    esac
done
shift $((OPTIND - 1))
```

The option string `"hv:f:"` lists valid options. A letter followed by a colon requires an argument, which `getopts` places in `OPTARG`. The leading colon in `":hv:f:"` would enable silent error handling, letting the script print its own message. The variable `opt` receives the current option letter each iteration.

After parsing, `shift $((OPTIND - 1))` removes the consumed options from the positional parameters, leaving only the remaining arguments (often a filename or hostname). `OPTIND` is the index of the next argument to parse.

`getopts` handles only short options such as `-v`. For long options such as `--verbose`, parse manually in a loop with `case` or use an external helper. Long options are common in modern tools but require more code.

## 4. Input validation

Validation means checking that input has the expected form before using it. There are four layers to apply in order.

First, validate presence: is the argument supplied and non-empty? Use `${1:?}` or an explicit count check.

Second, validate type. A numeric port must contain digits only:

```bash
if [[ ! "$port" =~ ^[0-9]+$ ]]; then
    printf 'Error: port must be digits only\n' >&2
    exit 2
fi
if (( port < 1 || port > 65535 )); then
    printf 'Error: port out of range\n' >&2
    exit 2
fi
```

The regular expression `^[0-9]+$` anchors the match to the entire string, so `80abc` is rejected. The numeric range check then limits the value. Regular expressions in `[[ ]]` are described in [[Bash-Conditionals]].

Third, validate the value against an allowed set when possible. An action argument should be one of `start`, `stop`, or `status`. Use a `case` statement with a catch-all that rejects anything else.

Fourth, validate filesystem paths. Prefer standard paths under a known root, reject paths containing `..` where traversal would be dangerous, and use `--` with commands that accept options so a filename beginning with a dash is not interpreted as a flag.

> [!important]+ Validation is not sanitisation
> Rejecting bad input is different from escaping it. Escape or quote everything that reaches a command, even after validation. The two defences are complementary and both are required.

## 5. Security analysis: command injection through arguments

Command injection means an attacker's input is executed as part of a command. Arguments are the most common entry point for injection in shell scripts. Consider this unsafe pattern:

```bash
# UNSAFE: do not use
ping -c 1 "$target"
```

Quoting protects against word splitting, but if `target` begins with `-`, `ping` may interpret it as an option. The fix is to use `--` where supported, or to reject arguments that begin with a dash.

A more dangerous pattern uses `eval`:

```bash
# UNSAFE: do not use
eval "ping -c 1 $target"
```

Here the argument is concatenated into a string and then parsed again by the shell. An input such as `127.0.0.1; rm -rf /` executes a second command. Never use `eval` with untrusted input. There is almost always a safe alternative using quoted arrays:

```bash
ping_cmd=(ping -c 1 -- "$target")
"${ping_cmd[@]}"
```

The array holds fixed command words and one validated data argument. Expansion with `"${ping_cmd[@]}"` produces exactly one word per element, so no re-parsing occurs. Arrays are covered in [[Bash-Arrays]].

A third injection path is a wildcard in an argument passed to a command that performs pathname expansion. Quote the argument to prevent this. A fourth path is environment poisoning, where an argument is assigned to an exported variable that a child command interprets as configuration; sanitise the environment as described in [[Secure-Shell-Scripting]].

> [!warning]+ Authorized lab only
> The open port inspection script below inspects the local machine using `ss`. It does not connect to any remote host. Run it only on a system you own or are authorized to audit. Do not point port-scanning tools at systems outside your lab ranges.

## 6. Practical: an open port inspection script

This script lists listening TCP and UDP sockets on the local host, optionally filtered by port number or protocol. It uses `ss` from the iproute2 package, present on Ubuntu 24.04 and Kali 2025.x.

```bash
#!/usr/bin/env bash
# open_ports.sh - report listening sockets on the local host
# Version 1.0 - 2026-11-25
# Usage: ./open_ports.sh [-p PORT] [-t] [-u]
# Read-only local inspection. Run only on authorized systems.

set -euo pipefail

SS_CMD="$(command -v ss)"
port_filter=""
proto_filter="all"

usage() {
    printf 'Usage: %s [-p PORT] [-t] [-u]\n' "$0"
    printf '  -p PORT  show only this port\n'
    printf '  -t       TCP only\n'
    printf '  -u       UDP only\n'
}

parse_args() {
    local opt
    while getopts ":hp:tu" opt; do
        case "$opt" in
            h) usage; exit 0 ;;
            p) port_filter="$OPTARG" ;;
            t) proto_filter="tcp" ;;
            u) proto_filter="udp" ;;
            :) printf 'Error: option -%s needs an argument\n' "$OPTARG" >&2; exit 2 ;;
            \?) printf 'Error: invalid option -%s\n' "$OPTARG" >&2; exit 2 ;;
        esac
    done
    shift $((OPTIND - 1))

    if [[ $# -ne 0 ]]; then
        printf 'Error: unexpected argument: %s\n' "$1" >&2
        exit 2
    fi

    if [[ -n "$port_filter" ]]; then
        if [[ ! "$port_filter" =~ ^[0-9]+$ ]]; then
            printf 'Error: port must be digits only\n' >&2
            exit 2
        fi
        if (( port_filter < 1 || port_filter > 65535 )); then
            printf 'Error: port out of range 1-65535\n' >&2
            exit 2
        fi
    fi
}

collect_sockets() {
    local -a ss_args=(-H -l -n)
    case "$proto_filter" in
        tcp) ss_args+=(-t) ;;
        udp) ss_args+=(-u) ;;
        all) ss_args+=(-t -u) ;;
    esac
    "$SS_CMD" "${ss_args[@]}"
}

main() {
    parse_args "$@"
    printf '=== Listening sockets: protocol=%s filter=%s ===\n' \
        "$proto_filter" "${port_filter:-any}"
    printf '%-8s %-22s %-22s %s\n' "PROTO" "LOCAL" "PEER" "STATE"
    printf '%s\n' "--------------------------------------------------------------"

    local line proto local_addr peer_addr state port_part
    while IFS= read -r line; do
        read -r proto local_addr peer_addr state _ <<< "$line"
        if [[ -n "$port_filter" ]]; then
            port_part="${local_addr##*:}"
            [[ "$port_part" == "$port_filter" ]] || continue
        fi
        printf '%-8s %-22s %-22s %s\n' \
            "$proto" "$local_addr" "$peer_addr" "$state"
    done < <(collect_sockets)
}

main "$@"
exit 0
```

### 6.1 Line-by-line explanation

Lines 7 and 8 resolve `ss` and initialise the filter variables. Line 9 sets the protocol filter to `all`.

Lines 11 to 16 define `usage`, which prints help text. Line 18 begins `parse_args`. The option string `":hp:tu"` starts with a colon, which tells `getopts` to stay silent on errors so the script can print its own messages. `p:` requires an argument. The `h` option prints help and exits. The `t` and `u` options set the protocol filter. The `:` case catches a missing option argument and `?` catches an unknown option; both print an error and exit with status 2.

Line 34 removes parsed options from the positional parameters. Lines 36 to 39 reject any leftover argument, which prevents a typo from being silently ignored. Lines 41 to 51 validate the port: first the digit-only regular expression, then the numeric range using `(( ))`. Arithmetic evaluation treats the string as a number, which is safe here because the regular expression already guaranteed digits.

Lines 53 to 62 define `collect_sockets`. It builds an array of flags for `ss`: `-H` removes the header, `-l` lists listening sockets, `-n` shows numeric addresses instead of resolving names, and the protocol flags are appended according to the filter. Running `"$SS_CMD" "${ss_args[@]}"` passes each element as one argument. Because the arguments are built in code rather than from user input, and the port filter is applied later in the loop, there is no injection path.

Lines 64 to 81 define `main`. It calls `parse_args "$@"` to forward all script arguments. It prints a header, then reads each line of `ss` output from process substitution. Line 74 splits the line into fields with a here-string (`<<< "$line"`), which feeds a string to a command as standard input. The `_` variable absorbs extra fields. Lines 76 to 79 apply the optional port filter: `${local_addr##*:}` removes everything up to the last colon, leaving the port part. If it does not match, `continue` skips the row. Line 80 prints the row.

Lines 83 and 84 call `main` and exit with status zero.

### 6.2 Illustrative output

This output is illustrative from a lab VM and will differ on your system.

```text
=== Listening sockets: protocol=all filter=any ===
PROTO    LOCAL                  PEER                   STATE
--------------------------------------------------------------
tcp      LISTEN                 0.0.0.0:22             0.0.0.0:*
tcp      LISTEN                 127.0.0.1:631          0.0.0.0:*
udp      UNCONN                 0.0.0.0:68             0.0.0.0:*
```

Note that `ss -H` output column order can vary by version. On some releases the state column appears before the local address. Check `ss -ln` on your system and adjust the field parsing if the output differs. This version difference is not verified across all distributions.

### 6.3 Detection and remediation

To detect unexpected listeners over time, run this script from cron and diff consecutive outputs, as shown in [[Cron-Jobs]]. A new listening port is a common indicator of unauthorised service installation. Remediation starts with identifying the owning process using `sudo ss -lntp`, then stopping the service if it is not approved.

## 7. Advanced practice

For long options, a manual loop is straightforward:

```bash
while [[ $# -gt 0 ]]; do
    case "$1" in
        --port) port_filter="$2"; shift 2 ;;
        --help) usage; exit 0 ;;
        *) printf 'Unknown option: %s\n' "$1" >&2; exit 2 ;;
    esac
done
```

Remember to check that `$2` exists before reading it, or `set -u` will stop the script with an unbound variable error.

Argument files are useful when the command line becomes long. A script can accept `@filename` and read arguments from that file, but the file must be validated and its contents must never be passed to `eval`.

Environment variables are another input channel. A script that reads `AUDIT_DIR` from the environment should validate it exactly as it validates a command-line argument, because the environment is controlled by the caller.

## 8. Common mistakes

Using `$*` instead of `$@` when forwarding arguments collapses them into one word and breaks filenames with spaces.

Forgetting to quote `"$@"` has the same effect. The correct form is always `"$@"`.

Using `getopts` without `shift $((OPTIND - 1))` leaves the options in the positional parameters, so any code expecting a filename sees `-v` instead.

Placing `getopts` in a subshell, for example inside a pipeline, loses the variable updates because the loop runs in a child process. This relates to the subshell trap in [[Bash-Loops]].

Trusting an argument because it "looks like a number" is unsafe. Always apply the regular expression and range check before arithmetic evaluation.

Using `eval` to parse arguments is never necessary for ordinary scripts and introduces a serious injection flaw.

## 9. A worked parsing example

The following function shows the complete parsing flow: silent `getopts` handling, separate variables for each option, shifted positional parameters, validation of the remainder, and a final consistency check.

```bash
parse_scan_args() {
    local opt
    verbose=0
    port=""
    target=""

    while getopts ":hv:p:" opt; do
        case "$opt" in
            h) usage; exit 0 ;;
            v) verbose=1 ;;
            p) port="$OPTARG" ;;
            :) printf 'Error: -%s needs a value\n' "$OPTARG" >&2; exit 2 ;;
            \?) printf 'Error: unknown option -%s\n' "$OPTARG" >&2; exit 2 ;;
        esac
    done
    shift $((OPTIND - 1))

    if [[ $# -ne 1 ]]; then
        printf 'Error: expected exactly one target\n' >&2
        exit 2
    fi
    target="$1"

    if [[ -n "$port" && ! "$port" =~ ^[0-9]+$ ]]; then
        printf 'Error: port must be digits\n' >&2
        exit 2
    fi
    if [[ "$target" == -* ]]; then
        printf 'Error: target must not start with a dash\n' >&2
        exit 2
    fi
}
```

Line 4 to 6 initialise the output variables so strict mode does not see them as unset. The leading colon in the option string enables silent error handling. The `:` and `?` cases produce custom messages. Line 19 removes parsed options, leaving the target. Line 22 enforces exactly one target. Lines 27 to 29 validate the port. Lines 30 to 32 reject a target beginning with a dash, which prevents it being interpreted as an option by a later command.

Calling `parse_scan_args -v -p 443 192.168.56.10` sets `verbose=1`, `port=443`, and `target=192.168.56.10`. Calling it with `-p 443 -v` also works because `getopts` accepts options in any order. Calling it with `-x` exits with status 2 and a clear message.

## References

- [GNU Bash Manual, "Positional Parameters"](https://www.gnu.org/software/bash/manual/bash.html#Positional-Parameters) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [GNU Bash Manual, "The Getopts Builtin"](https://www.gnu.org/software/bash/manual/bash.html#index-getopts) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`ss(8)` man page](https://man7.org/linux/man-pages/man8/ss.8.html) - iproute2 project, current. Accessed 2026-11-25.
- [OWASP, "Command Injection"](https://owasp.org/www-community/attacks/Command_Injection) - OWASP Foundation, current. Accessed 2026-11-25.
- [CWE-78, "Improper Neutralization of Special Elements used in an OS Command"](https://cwe.mitre.org/data/definitions/78.html) - MITRE, current. Accessed 2026-11-25.
- [ShellCheck Wiki, "SC2086: Double quote to prevent globbing and word splitting"](https://www.shellcheck.net/wiki/SC2086) - ShellCheck contributors, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Command-line Parameters"](https://tldp.org/LDP/abs/html/parameters.html) - Mendel Cooper, current. Accessed 2026-11-25.
- [GNU Bash Manual, "Shell Pattern Matching"](https://www.gnu.org/software/bash/manual/bash.html#Pattern-Matching) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
