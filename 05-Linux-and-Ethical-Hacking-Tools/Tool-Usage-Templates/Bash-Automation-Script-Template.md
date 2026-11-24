---
title: Bash Automation Script Template
aliases:
  - Bash Automation Script Template
  - Shell Script Template
tags:
  - template
  - bash
  - automation
  - ethical-hacking
type: template
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash Automation Script Template

> [!info]+ Key idea
> A Bash automation note must be a complete, runnable script with strict mode, argument parsing, error handling, a cleanup trap, and a scope guard. This template supplies that skeleton with a working host-list validator that uses only coreutils and grep.

> [!warning]+ Authorized scope
> The example script refuses to emit any address outside the lab private ranges. Never remove that guard to make a script work on public targets. Use it only inside your own lab VM.

## 1. Purpose of this template

Bash is the glue of Linux security work. It connects tools, filters text, and turns a sequence of manual commands into one repeatable action. But Bash fails quietly by default: an unset variable becomes an empty string, a failed pipeline can still report success, and a typo can write to the wrong file. A teaching script must therefore show the safety settings that turn silent failures into loud ones.

This template requires a concrete structure: purpose, environment, input and output contract, the complete script, an explanation of each layer, a worked run, verification, error handling, safety notes, and cleanup. The script is complete, not a fragment. A learner should be able to copy it into a lab VM, make it executable, and run it with no extra packages.

The example validates a list of lab hosts and writes a cleaned list. It performs no network activity, which makes it safe and easy to test with generated input. Its scope guard demonstrates the habit of encoding the lab boundary in the program instead of trusting the operator.

## 2. When to use this template

Use this template for any Bash automation note in the domain: inventory checks, log summarising, parsing tool output, batch file operations, or wrapping a command with safe defaults. Use [[Python-Automation-Script-Template]] when the task needs structured parsing, complex data, or library support. Use [[Command-Reference-Template]] for the individual commands the script calls.

Do not use this template for a general Bash lesson. Shell concepts and builtin commands belong in the Linux fundamentals module. This template assumes the reader can read a variable, a loop, and a conditional.

## 3. The template structure

The block below is the reusable note structure. It names every heading a Bash automation note should contain.

```text
# Automate <task> with Bash

> [!info]+ Key idea
> <One sentence naming the task and why a script is more reliable.>

> [!warning]+ Authorized use only
> <The exact lab boundary and the rule that the script enforces it.>

## 1. Purpose
<What manual task this replaces and why automation helps.>

## 2. Environment and dependencies
Shell: Bash 5.x.
Operating system: Ubuntu 24.04 or Kali 2025.x.
Required commands: <list coreutils or other tools>.

## 3. Input and output contract
Input: <file format and a sample path>
Output: <file format and a sample path>
Behaviour on bad input: <clear message and non-zero exit status>

## 4. Safety design
<Which checks enforce scope and what the script refuses to process.>

## 5. Complete script
<The full runnable script with strict mode, usage, functions, trap, and main.>

## 6. How the script works
<Explain each layer from shebang to exit status.>

## 7. Worked run
<Exact commands to make it executable and run it in the lab.>

## 8. Verification
<How to confirm the output with a second command.>

## 9. Error handling and common failures
<Table of message, cause, and fix.>

## 10. Cleanup
<What generated files to remove and what snapshot to restore.>

## References
<Five to ten primary sources with the access date 2026-11-25.>
```

## 4. Complete worked script

The program below reads a file of host addresses, skips comments and blank lines, keeps only addresses in the authorized lab ranges, writes the cleaned list, and prints a summary. It uses only Bash, grep, and coreutils. It performs no network activity.

```bash
#!/usr/bin/env bash
#
# validate_lab_hosts.sh - filter a host list down to authorized lab ranges
# Version 1.0 - 2026-11-25
# Usage: ./validate_lab_hosts.sh [-v] <input-file> <output-file>
# Runs on Ubuntu 24.04 and Kali 2025.x with Bash 5.x and coreutils.

set -euo pipefail
IFS=$'\n\t'

readonly PROGNAME="${0##*/}"
readonly TMP_FILE="$(mktemp)"

log() {
    printf '%s: %s\n' "$PROGNAME" "$*" >&2
}

die() {
    log "ERROR: $*"
    exit 1
}

cleanup() {
    local status=$?
    rm -f "$TMP_FILE"
    exit "$status"
}
trap cleanup EXIT

usage() {
    cat <<'EOF'
Usage: validate_lab_hosts.sh [-v] <input-file> <output-file>

Reads one address per line and writes only in-scope lab addresses.
Comments starting with # and blank lines are ignored.

  -v    verbose logging of skipped lines
  -h    show this help
EOF
}

in_scope() {
    local address="$1"
    if printf '%s' "$address" | grep -Eq '^192\.168\.56\.[0-9]+$'; then
        return 0
    fi
    if printf '%s' "$address" | grep -Eq '^10\.0\.0\.[0-9]+$'; then
        return 0
    fi
    if printf '%s' "$address" | grep -Eq '^172\.16\.[0-9]+\.[0-9]+$'; then
        return 0
    fi
    return 1
}

main() {
    local verbose=0
    local opt
    while getopts ':vh' opt; do
        case "$opt" in
            v) verbose=1 ;;
            h) usage; exit 0 ;;
            :) die "option -$OPTARG needs an argument" ;;
            ?) die "unknown option -$OPTARG" ;;
        esac
    done
    shift $((OPTIND - 1))

    if (( $# != 2 )); then
        usage >&2
        die "expected exactly two file arguments"
    fi

    local input_file="$1"
    local output_file="$2"

    if [[ ! -f "$input_file" ]]; then
        die "input file not found: $input_file"
    fi
    if [[ ! -r "$input_file" ]]; then
        die "input file is not readable: $input_file"
    fi

    local total=0
    local kept=0
    local skipped=0
    local line

    while IFS= read -r line || [[ -n "$line" ]]; do
        line="${line%%#*}"
        line="${line//[[:space:]]/}"
        [[ -z "$line" ]] && continue
        total=$(( total + 1 ))

        if in_scope "$line"; then
            printf '%s\n' "$line" >> "$TMP_FILE"
            kept=$(( kept + 1 ))
        else
            skipped=$(( skipped + 1 ))
            if (( verbose )); then
                log "skipping out-of-scope address: $line"
            fi
        fi
    done < "$input_file"

    if (( kept == 0 )); then
        die "no in-scope addresses found in $input_file"
    fi

    if ! cp "$TMP_FILE" "$output_file"; then
        die "could not write output file: $output_file"
    fi

    log "read $total addresses, kept $kept, skipped $skipped"
    log "wrote $output_file"
    return 0
}

main "$@"
```

### 4.1 Why this skeleton is safe and complete

The script opens with a shebang and a header comment that records purpose, version, usage, and supported systems. Strict mode sets errexit, nounset, and pipefail so a failed command stops the script. A temporary file is created with mktemp and removed by an EXIT trap, so no stale file is left behind. The trap saves the current exit status before cleaning up and then exits with that saved value, because otherwise a successful rm would hide an error from the calling shell. Functions are defined before main, and the entry point is the last line.

Error handling covers missing arguments, an unknown option, an option without its argument, a missing or unreadable input file, an unwritable output, and an input that yields no in-scope hosts. Each failure goes through die, which logs the program name and exits non-zero. The scope guard uses anchored regular expressions for the three lab ranges taught in this domain, and addresses that fail all three are skipped with a warning in verbose mode.

## 5. Worked run

Create a generated host list in the lab VM and run the script. These commands are run as a normal user; no privileges are needed.

```bash
chmod +x validate_lab_hosts.sh
printf '%s\n' '192.168.56.10' '# a comment' '8.8.8.8' '10.0.0.5' '' > hosts.txt
./validate_lab_hosts.sh -v hosts.txt lab-hosts.txt
cat lab-hosts.txt
```

The script prints a summary to standard error and writes two lines to lab-hosts.txt. The public address is skipped, which demonstrates the scope guard. The output is described rather than invented because the exact summary text depends on the input file.

## 6. Verification and common failures

Verification uses an independent command. Count lines in the output with wc -l and confirm that grep finds no public address in it. Confirm that the temporary file was removed by listing the temp directory before and after the run.

| Message or symptom | Cause | Fix |
| expected exactly two file arguments | Wrong number of arguments | Pass input then output as shown in usage |
| input file not found | Wrong path or working directory | Use an absolute path and run ls first |
| no in-scope addresses found | Generated list used public ranges | Use 192.168.56.0/24 or another lab range |
| permission denied on chmod | File is on a noexec mount or not owned | Copy the script into the home directory |
| command not found for grep | Extremely minimal environment | Install coreutils and grep from the official repository |

## 7. Safety and ethics reminder

State the authorized boundary at the top of every automation note and repeat it in the safety design section. Prefer scripts that filter prepared files over scripts that send packets. If a script must contact a target, include a scope guard and a dry-run mode. Never embed real credentials. Remind the reader that a script repeats mistakes quickly, so a weak scope check can cause much more damage than a manual error. Do not disable a firewall or security control to make a script work.

## 8. Cleanup

Delete the generated host list and output file after the exercise, or move them into the lab evidence folder if a report needs them. Restore the VM snapshot if the script was run in a shared environment. Keep the script in the vault as a reusable template.

## Extending the skeleton safely

The validator shown above is deliberately read-only apart from its output file. When you extend it, keep that property for as long as possible. A useful first extension is to accept an output directory instead of a file and name the result after the input. Validate that the directory exists before writing. A second extension is to emit a summary counts file alongside the cleaned list. Build both files from the same in-memory rows so the two outputs cannot disagree about what was kept.

If you add a command that contacts a target, introduce a dry-run flag first and make it the default. The dry run should print each command it would execute without running it. Only an explicit flag should enable live behaviour, and the scope function must still run before any target is accepted. Explain in the note that the dry run is how the learner verifies the scope guard. Never remove the guard to make an exercise work; a script repeats mistakes far faster than a person typing commands.

Quoting is the most common source of subtle Bash bugs. Use double quotes around variable expansions so spaces in paths do not split arguments. Use local inside functions so variables do not leak into the rest of the script. Prefer printf over echo when output must be predictable. Keep arrays and process substitution out of a teaching skeleton unless the task truly needs them, because a reader who cannot explain a line should not copy it. Explain every unusual construct in the walkthrough rather than leaving it as clever code.

## Pre-save validation checklist

Before saving, run the script on a generated input file and confirm it exits zero. Test at least one failure path, such as a missing file or an input containing only public addresses, and confirm the message is clear and the status is non-zero. Check that the script has a shebang, strict mode, a usage function, named functions, an EXIT trap, and a final call to main. Verify that the scope guard rejects out-of-scope addresses and that no temporary file remains after a run. Confirm all code blocks have language identifiers and that every reference ends with Accessed 2026-11-25.

## References

- Bash Reference Manual — Free Software Foundation, current. https://www.gnu.org/software/bash/manual/. Accessed 2026-11-25.
- Bash manual on set builtin — Free Software Foundation, current. https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html. Accessed 2026-11-25.
- GNU grep manual — Free Software Foundation, current. https://www.gnu.org/software/grep/manual/. Accessed 2026-11-25.
- GNU coreutils manual — Free Software Foundation, current. https://www.gnu.org/software/coreutils/manual/. Accessed 2026-11-25.
- mktemp man page — Linux Kernel Organization, current. https://man7.org/linux/man-pages/man1/mktemp.1.html. Accessed 2026-11-25.
- Linux man-pages project — Linux Kernel Organization, current. https://www.kernel.org/doc/man-pages/. Accessed 2026-11-25.
- Kali Linux Documentation — Offensive Security, current. https://www.kali.org/docs/. Accessed 2026-11-25.
- NIST SP 800-115 Technical Guide to Information Security Testing — NIST, 2008. https://csrc.nist.gov/pubs/sp/800/115/final. Accessed 2026-11-25.
