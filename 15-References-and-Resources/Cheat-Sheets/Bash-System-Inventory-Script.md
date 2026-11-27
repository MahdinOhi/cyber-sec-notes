---
title: Bash System Inventory Script Guide
module: References and Resources
category: Cheat Sheets
resource_type: script
difficulty: beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - bash
  - linux
  - inventory
  - script
url: https://www.gnu.org/software/bash/manual/
related_modules:
  - 15-References-and-Resources/Documentation
  - 05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals
  - 02-System-Security/System-Hardening
---

# Bash System Inventory Script Guide

> [!info]+ Key idea
>
> This guide builds a read-only Bash script that records host, operating system, CPU, memory, disk, interface, and account facts into one CSV file for a lab machine.

> [!warning]+ Validation status
>
> Code in this guide is NOT_TESTED. It was not executed in this environment. All example values are illustrative and use synthetic lab names. Run the script only on systems you own or administer.

---

## Purpose

A system inventory is a snapshot of basic facts about a machine. It helps you document a lab baseline, compare a host before and after a change, and notice unexpected accounts or interfaces.

This script collects a small, safe set of read-only facts. It does not change configuration, does not install packages, and does not require root. The output is a CSV with three columns: section, key, and value. That shape is easy to filter and import.

Broader hardening guidance belongs in `02-System-Security/System-Hardening/`. Basic Linux commands belong in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`.

---

## Script Workflow

```mermaid
flowchart TD
  A["Create empty CSV"] --> B["Collect identity and OS facts"]
  B --> C["Collect CPU memory and disk facts"]
  C --> D["Collect interface and account facts"]
  D --> E["Write one quoted row per fact"]
```

The diagram shows read-only collection followed by output. Nothing in the chain changes the machine. Each section is written as it is collected.

---

## Prerequisites

- A Linux lab machine with Bash 4 or newer.
- Standard utilities: `uname`, `hostname`, `lscpu`, `free`, `df`, `ip`, `getent`, and `date`.
- A writable output directory.
- Permission to read local account information. Most facts need no elevated rights.

Check which utilities exist before running the script. Missing tools are reported but do not stop the run.

---

## Dependencies and Installation

No packages are installed by this guide. The script depends on utilities that ship with common Linux distributions. If a utility is missing, install it from your distribution package manager in the lab.

Save the code as `lab_inventory.sh`.

```bash
mkdir -p ~/lab/inventory && cd ~/lab/inventory
nano lab_inventory.sh
chmod +x lab_inventory.sh
```

The `chmod` command marks the file executable. Keep the script in your home directory. Do not place it in a system directory.

---

## Complete Code

```bash
#!/usr/bin/env bash
## Read-only system inventory for an authorized lab machine.
set -euo pipefail

OUTPUT="${1:-inventory.csv}"

emit() {
    local section="$1"
    local key="$2"
    local value="$3"
    value="${value//\"/\"\"}"
    printf '"%s","%s","%s"\n' "$section" "$key" "$value"
}

run_or_missing() {
    if command -v "$1" >/dev/null 2>&1; then
        "$@"
    else
        printf 'MISSING_TOOL:%s\n' "$1"
    fi
}

: > "$OUTPUT"

emit "meta" "captured_utc" "$(date -u +"%Y-%m-%dT%H:%M:%SZ")"
emit "meta" "script_version" "1.0"
emit "host" "hostname" "$(hostname)"

if command -v hostnamectl >/dev/null 2>&1; then
    emit "os" "pretty_name" "$(hostnamectl --pretty 2>/dev/null || true)"
fi

emit "os" "kernel" "$(uname -sr)"
emit "os" "architecture" "$(uname -m)"

if command -v lscpu >/dev/null 2>&1; then
    emit "cpu" "model" "$(lscpu | awk -F: '/Model name/{gsub(/^ +/,"",$2); print $2}')"
    emit "cpu" "logical_cpus" "$(lscpu | awk -F: '/^CPU\(s\)/{gsub(/^ +/,"",$2); print $2}')"
fi

if command -v free >/dev/null 2>&1; then
    emit "memory" "summary" "$(free -h | awk 'NR==2{print "total=" $2 " used=" $3 " free=" $4}')"
fi

if command -v df >/dev/null 2>&1; then
    while read -r filesystem size used avail mounted; do
        emit "disk" "$mounted" "size=$size used=$used avail=$avail device=$filesystem"
    done < <(df -h -x tmpfs -x devtmpfs | tail -n +2)
fi

if command -v ip >/dev/null 2>&1; then
    while read -r line; do
        emit "network" "interface" "$line"
    done < <(ip -brief address show 2>/dev/null || true)
fi

emit "accounts" "user_count" "$(getent passwd | wc -l)"
while IFS=: read -r name _ uid gid _ home shell; do
    if [ "$uid" -ge 1000 ] || [ "$(run_or_missing id -u)" = "$uid" ]; then
        emit "accounts" "user:$name" "uid=$uid gid=$gid home=$home shell=$shell"
    fi
done < <(getent passwd)

printf 'Inventory written to %s\n' "$OUTPUT"
```

---

## Code Explanation

`set -euo pipefail` makes the script exit on an error, treat unset variables as errors, and report failures in a pipeline. This is a common Bash safety setting.

`emit` writes one CSV row. It doubles any double quotes inside the value, which is the CSV escaping rule. The `printf` format wraps each field in quotes. The three columns are section, key, and value.

`run_or_missing` checks for a command before calling it. If the command is absent, it returns a `MISSING_TOOL` string instead of failing the script.

`: > "$OUTPUT"` truncates the output file at the start. The output path comes from the first argument, with `inventory.csv` as the default.

`hostnamectl --pretty` reads the descriptive host name. `uname -sr` reports the kernel name and release. `uname -m` reports the machine architecture.

`lscpu` output is parsed with `awk`. The `-F:` flag splits fields at colons. The `gsub` call removes leading spaces. `free -h` prints human-readable memory totals, and `awk 'NR==2'` selects the memory row.

`df -h` lists file systems with human-readable sizes. The `-x` options exclude temporary file systems. `tail -n +2` drops the header. The `while read` loop turns each line into a CSV row.

`ip -brief address show` prints one compact line per interface. `getent passwd` reads the local account database. The loop records accounts with a uid of 1000 or higher, which are typical ordinary users on many distributions. The `run_or_missing id -u` call also includes the current user on systems with a different uid scheme.

The process substitution `<(...)` feeds command output into a loop without creating a temporary file. This is a Bash feature, not a POSIX sh feature.

---

## Execution

Run the script with the default output name.

```bash
./lab_inventory.sh
```

Or supply a path.

```bash
./lab_inventory.sh /home/lab-user/lab/inventory/baseline.csv
```

Inspect the result.

```bash
column -s, -t baseline.csv | head -30
```

Run the script twice, once before and once after a lab change, then compare the files with `diff`. Keep both snapshots. Do not overwrite the baseline.

---

## Output Format

The console prints one line with the output path.

```text
Inventory written to baseline.csv
```

The CSV has a headerless three-column shape.

```csv
"meta","captured_utc","2026-11-01T09:20:00Z"
"host","hostname","lab-vm-01"
"os","kernel","Linux 6.8.0-lab"
"cpu","logical_cpus","4"
"memory","summary","total=7.8Gi used=2.1Gi free=5.7Gi"
"accounts","user_count","14"
```

All values are illustrative synthetic lab data. Real values must come from the actual machine. Record the host name and the capture time in your notes.

---

## Error Handling

The script reports missing utilities inline through `run_or_missing` and the `command -v` guards. A missing tool produces `MISSING_TOOL:<name>` instead of an empty value.

Common failures are listed below.

| Failure | Cause | Response |
|---|---|---|
| `Permission denied` | Script not executable | Run `chmod +x lab_inventory.sh` |
| `command not found` for Bash features | Run with `sh` instead of Bash | Execute as `./lab_inventory.sh` or `bash lab_inventory.sh` |
| Empty output file | Output path not writable | Choose a path in your home directory |
| `MISSING_TOOL:lscpu` | Utility not installed | Install from your lab package manager |
| `getent passwd` empty | Unusual name service configuration | Record the limitation in notes |

When a field is missing, leave the explanation in the report. An inventory with a documented gap is more trustworthy than one that silently omits data.

---

## Security Considerations

- The script is read-only. Do not add commands that change users, permissions, or services.
- Account names and home directories are sensitive. Store the CSV with restricted permissions.
- Do not send inventories to external services. They reveal internal structure.
- Run on a lab machine, not a production host, until you have reviewed every command.
- The output can help an attacker. Treat it as internal documentation.
- Never include password hashes in the inventory. The script only reads the account list.

---

## API Limits

The script makes no network calls and uses no application programming interface, shortened to API. There is no key and no rate limit. It runs local utilities only.

Each local utility has its own performance cost. `df` and `lscpu` are fast. Large account databases make the `getent` loop slower. Keep the run infrequent rather than continuous.

---

## Limitations

The inventory is a snapshot, not a monitoring system. It does not show changes over time unless you keep multiple files and compare them manually.

The account filter assumes uid 1000 as the ordinary user threshold. Some distributions start at uid 500. Adjust the value for your lab and record the change.

The script does not collect installed packages, running services, listening ports, or scheduled tasks. Those belong in a separate inventory. Adding them increases the script's size and the chance of a mistake.

Parsing `lscpu` and `df` output with `awk` depends on their text format. Different locales or utility versions can change the wording. Verify the output in your lab.

---

## Testing Method

Validation is NOT_TESTED in this environment. To test the script in your lab, follow these steps.

First, run `bash -n lab_inventory.sh`. This checks syntax without executing commands. It must report no errors.

Second, if `shellcheck` is installed, run `shellcheck lab_inventory.sh`. Fix any reported issues before use.

Third, run the script on a lab virtual machine and open the CSV. Confirm that the capture time is recent and that the host name matches the machine.

Fourth, manually compare one field. Run `hostname` in a terminal and check that the CSV row matches.

Fifth, test the missing-tool path by running the script in a minimal container. Any absent utility should appear as `MISSING_TOOL` rather than stopping the run.

Sixth, record the distribution, Bash version, and date in your lab notes. Repeat the test after a system upgrade because utility output can change.

---

## Interpretation Guide

The inventory is most valuable when you compare two runs. A single snapshot has no baseline. Capture one after building the lab machine and keep it unchanged. Take another after an exercise or a configuration change.

A new entry in the `accounts` section is the first thing to review. A new user with a home directory under `/home` is common in labs. A new user with a system shell under `/bin` deserves a closer look, especially if nobody created it deliberately.

A changed `network` row can mean a new virtual interface, a changed address, or a bridge added by a lab tool. Compare the interface name as well as the address. Names can change after a kernel upgrade, which is not necessarily suspicious.

Disk rows show capacity, not content. A sudden drop in available space can come from a downloaded image or a log file. Do not infer data exfiltration from a size change alone.

The `meta` section records when the snapshot was taken. If that value is missing or wrong, the whole comparison becomes unreliable. Confirm that the host clock is correct before you trust ordering between two machines.

Every value in the CSV was produced by a local utility that can be replaced on a compromised machine. In a real incident, run trusted tools from controlled media. In a lab, note that this script assumes a trusted operating system.

---

## Common Questions

Why use CSV instead of a text report? CSV can be filtered and compared with standard tools. A paragraph is easy to read once and hard to diff. Keep both if you need a narrative.

Why exclude temporary file systems from `df`? Their size changes constantly with running processes. Including them makes comparisons noisy. Add them back only when your lab exercise involves temporary storage.

Can the script detect a compromised host? Only indirectly. It records facts that you compare with a baseline. Detection comes from your review, not from the script.

---

## Related Notes

- [[Bash-Scripting-Cheat-Sheet]] for shell syntax reference.
- [[Linux-Commands-Cheat-Sheet]] for the individual utilities used here.
- [[PowerShell-User-Audit-Script]] for the Windows equivalent of the account section.
- Path text: `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`, `02-System-Security/System-Hardening/`.

---

## References

- GNU Bash Reference Manual. https://www.gnu.org/software/bash/manual/ — Accessed 2026-11-27.
- GNU Coreutils manual. https://www.gnu.org/software/coreutils/manual/ — status REVIEW_REQUIRED, not fetched during this pass.
- util-linux documentation. https://www.kernel.org/pub/linux/utils/util-linux/ — status REVIEW_REQUIRED, not fetched during this pass.
- ShellCheck, static analysis for shell scripts. https://www.shellcheck.net/ — status REVIEW_REQUIRED, not fetched during this pass.
