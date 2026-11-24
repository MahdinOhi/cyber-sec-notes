---
title: Bash File Handling
aliases:
  - Shell Temporary Files
  - Atomic File Writes
tags:
  - bash
  - scripting
  - files
  - mktemp
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash File Handling

> [!info]+ Key idea
> Safe file handling in Bash means creating temporary files with `mktemp`, writing to them with a restrictive umask, moving them into place atomically, and removing them with a `trap` even when the script fails. Predictable filenames in shared directories are a classic privilege-escalation path.

## 1. Fundamentals: files, paths, and permissions

Scripts create, read, and move files constantly. A path is a string that identifies a file's location. An absolute path starts at the root directory, such as `/var/tmp/audit.txt`. A relative path is resolved against the current working directory, such as `./audit.txt`. Scripts should prefer absolute paths or paths derived from a known root, because the working directory can change.

File permissions determine who can read, write, or execute a file. The `umask` is a shell setting that removes permission bits from newly created files. A umask of `077` creates files with mode `600`, readable and writable only by the owner. A umask of `022` creates mode `644`. Setting a restrictive umask at the start of a script is a cheap and effective defence:

```bash
umask 077
```

The `install` command creates a file or directory with specified permissions in one step, avoiding a window where a file exists with loose permissions:

```bash
install -m 600 /dev/null report.txt
```

Creating a file with a predictable name in a world-writable directory is dangerous. An attacker can pre-create that name as a symbolic link to a sensitive file, causing the script to overwrite the target. The `mktemp` command solves this by generating a unique name atomically:

```bash
tmp_file="$(mktemp)"          # file in /tmp
tmp_dir="$(mktemp -d)"        # directory in /tmp
tmp_custom="$(mktemp -p /var/tmp audit.XXXXXX)"
```

`mktemp` creates the file with mode `600` and returns its path. The `X` characters in a template are replaced with random characters. Always capture the returned path and use that exact path; never rebuild it from a pattern.

## 2. Technical internals: inodes, links, and atomic replacement

A Unix filesystem stores file data in objects called inodes. A filename is a directory entry that points to an inode. A hard link is a second directory entry pointing to the same inode; both names refer to identical data. A symbolic link is a separate file whose content is the path to a target.

This distinction matters for safe writes. Writing directly to a file truncates and rewrites its inode in place. If the script fails halfway, the file is left incomplete. The atomic pattern avoids this: write the new content to a temporary file in the same directory, then rename the temporary file over the destination. The `rename` system call is atomic, meaning other processes see either the old file or the new file, never a partial one. Because both files are in the same directory, the rename cannot cross filesystems.

```bash
tmp="$(mktemp /var/tmp/report.XXXXXX)" 
printf 'data\n' > "$tmp"
mv -f -- "$tmp" /var/tmp/report.txt
```

The `--` argument to `mv` marks the end of options, preventing a filename beginning with a dash from being parsed as a flag. The `mv` command replaces the destination by renaming, preserving the atomic property.

Symbolic links create a specific hazard. If an attacker replaces the destination with a symbolic link, a naive write follows the link and modifies the target elsewhere. Renaming a temporary file over the link replaces the link itself rather than following it, which is safer. For directories, check with `-L` before writing, as covered in [[Bash-Conditionals]].

The `trap` builtin registers a handler that runs when the script receives a signal or exits. For temporary files, an EXIT trap is the reliable cleanup mechanism:

```bash
tmp="$(mktemp)"
trap 'rm -f -- "$tmp"' EXIT
```

Because the trap runs on normal exit, on `exit` from an error branch, and on many fatal signals, the temporary file does not survive the script. Single quotes around the trap command delay variable expansion until the trap fires, so `$tmp` holds its final value.

## 3. Security analysis

File handling is a major source of privilege escalation in shell scripts. Four risks stand out.

First, predictable temporary filenames enable symlink attacks. A script running as root that writes to `/tmp/report.txt` can be tricked into overwriting `/etc/passwd` if an attacker creates `/tmp/report.txt` as a symlink. `mktemp` prevents this.

Second, the time-of-check to time-of-use gap, abbreviated TOCTOU, appears when a script tests a path and then uses it. A robust script avoids relying on the check and instead uses safe primitives such as `mktemp` and atomic rename.

Third, weak permissions expose data. A file created with mode `666` in a shared directory can be read or modified by any local user. Set `umask 077` and use `install -m 600` for sensitive output.

Fourth, cleanup failures leak information. A script that exits early on an error may leave a temporary file containing account names, hashes, or tokens. An EXIT trap removes it regardless of the exit path.

> [!warning]+ Authorized lab only
> The security audit script below inspects file permissions and account settings on the local host and writes a report to a temporary file. Run it only on a system you own or are explicitly authorized to audit, such as a lab VM on `192.168.56.0/24`. Do not use its findings against systems you do not control.

## 4. Practical: a basic security auditing script

This script performs a small local security audit: it checks the umask, searches for world-writable files without the sticky bit, lists accounts with UID 0, and reports the SSH root-login setting if the config file exists. It writes results to a temporary file, then moves them atomically to the requested report path. It uses a trap for cleanup.

```bash
#!/usr/bin/env bash
# basic_security_audit.sh - small read-only local security audit
# Version 1.0 - 2026-11-25
# Usage: ./basic_security_audit.sh [output_file]
# Run only on systems you are authorized to audit.

set -euo pipefail
umask 077

OUTPUT="${1:-/var/tmp/security_audit.txt}"
FIND_CMD="$(command -v find)"
AWK_CMD="$(command -v awk)"
GREP_CMD="$(command -v grep)"

TMP_FILE="$(mktemp /var/tmp/audit.XXXXXX)"
cleanup() {
    rm -f -- "$TMP_FILE"
}
trap cleanup EXIT

write_line() {
    printf '%s\n' "$1" >> "$TMP_FILE"
}

check_umask() {
    write_line "[Umask]"
    write_line "Current umask: $(umask)"
    write_line ""
}

check_world_writable() {
    write_line "[World-writable files without sticky bit]"
    local path
    while IFS= read -r -d '' path; do
        write_line "$path"
    done < <("$FIND_CMD" /home /var/tmp -xdev -type f -perm -o+w -print0 2>/dev/null)
    write_line ""
}

check_uid_zero() {
    write_line "[Accounts with UID 0]"
    "$AWK_CMD" -F: '$3 == 0 {printf "%s (uid=%s)\n", $1, $3}' /etc/passwd >> "$TMP_FILE"
    write_line ""
}

check_ssh_root_login() {
    write_line "[SSH root login setting]"
    if [[ -r /etc/ssh/sshd_config ]]; then
        if "$GREP_CMD" -Eq '^[[:space:]]*PermitRootLogin[[:space:]]+yes' /etc/ssh/sshd_config; then
            write_line "PermitRootLogin is set to yes - review this setting"
        else
            write_line "No explicit PermitRootLogin yes found"
        fi
    else
        write_line "sshd_config not readable"
    fi
    write_line ""
}

main() {
    write_line "=== Basic security audit ==="
    write_line "Generated: $(date '+%Y-%m-%d %H:%M:%S %Z')"
    write_line ""
    check_umask
    check_world_writable
    check_uid_zero
    check_ssh_root_login
    mv -f -- "$TMP_FILE" "$OUTPUT"
    printf 'Report written to %s\n' "$OUTPUT" >&2
}

main "$@"
exit 0
```

### 4.1 Line-by-line explanation

Line 7 enables strict mode. Line 8 sets umask to `077`, so the temporary file and any other new file are owner-only.

Line 10 sets the output path with a default under `/var/tmp`. Lines 11 to 13 resolve external commands to absolute paths.

Line 15 creates a unique temporary file with a template. Lines 16 to 18 define `cleanup`, which removes that exact file, and line 19 registers it with `trap cleanup EXIT`. Because the trap fires on exit, the file is removed on success and on failure.

Lines 21 to 23 define `write_line`, which appends one line to the temporary file. Centralising writes means every report line uses the same safe path.

Lines 25 to 29 define `check_umask`. The `$(umask)` command substitution captures the current umask value.

Lines 31 to 38 define `check_world_writable`. It searches `/home` and `/var/tmp` for regular files with the world-write bit, using `-perm -o+w`. Standard error is discarded with `2>/dev/null` because unreadable directories are expected in a lab. Each path is read with NUL delimiter and written with `write_line`, so a filename with spaces stays intact.

Lines 40 to 44 define `check_uid_zero`. The `awk` search splits the passwd file on colons and prints any account whose third field (UID) equals zero. The output is appended directly to the temporary file.

Lines 46 to 58 define `check_ssh_root_login`. If the SSH daemon config is readable, a quiet extended-regular-expression grep looks for a line that sets `PermitRootLogin` to `yes`. The `-E` flag enables extended regular expressions and `-q` makes grep silent, returning only a status. The pattern `^[[:space:]]*` allows leading whitespace.

Lines 60 to 71 define `main`. It writes the header, calls each check, then moves the temporary file to the final output with `mv -f --`. After the move, the trap still runs at exit; `rm -f` on the old temporary path is harmless because the file no longer exists there. Line 70 prints confirmation to stderr.

Lines 73 and 74 call `main` and exit successfully.

### 4.2 Illustrative output

This output is illustrative from a lab VM and will differ on your system.

```text
$ cat /var/tmp/security_audit.txt
=== Basic security audit ===
Generated: 2026-11-25 11:05:33 UTC

[Umask]
Current umask: 0077

[World-writable files without sticky bit]
/home/labuser/shared_drop.txt

[Accounts with UID 0]
root (uid=0)
labadmin (uid=0)

[SSH root login setting]
No explicit PermitRootLogin yes found
```

### 4.3 Detection, remediation, and limitations

Detection is the report. Remediation in a lab: remove the world-write bit with `chmod o-w` on the listed file, investigate the second UID 0 account with `getent passwd labadmin`, and confirm the SSH setting with `sshd -T | grep permitrootlogin`.

The script has limits. It checks `/home` and `/var/tmp` only, misses ACLs, does not verify package integrity, and does not check SUID binaries, which are covered in [[Bash-Conditionals]]. It also does not clean the temporary file if the script is killed with SIGKILL, which cannot be trapped; this is an inherent limit of signal handling.

## 5. Advanced practice

Use `flock` to prevent two instances of a script from writing the same report:

```bash
exec 9> /var/tmp/audit.lock
flock -n 9 || { printf 'another instance is running\n' >&2; exit 1; }
```

Descriptor 9 holds the lock file. The `-n` flag makes `flock` fail immediately rather than wait. The lock is released when the script exits and closes the descriptor.

For recursive deletion of a temporary directory, use `mktemp -d` and `rm -rf -- "$tmp_dir"` in the trap. Always quote the directory variable and include `--` so a path beginning with a dash cannot be parsed as an option.

For cross-filesystem safety, create the temporary file in the same directory as the destination, using `mktemp "$dest_dir/.report.XXXXXX"`. This guarantees that the final `mv` is a rename on one filesystem and therefore atomic.

## 6. Common mistakes

Using `$$` in a temporary filename, such as `/tmp/report.$$`, creates a predictable name that an attacker can guess. Use `mktemp`.

Writing directly to the destination file leaves a partial file if the script fails. Write to a temporary file and move it into place.

Forgetting `umask 077` creates temporary output that other local users can read.

Using relative paths makes behaviour depend on the caller's working directory. Derive paths from a known root or use absolute paths.

Placing cleanup at the end of the script instead of in a trap leaves files behind on error. Register the trap immediately after creating the file.

## 7. Inspecting file metadata

Scripts often need facts about a file rather than its contents. The `stat` command reports metadata in a stable, parseable form when given a format string:

```bash
stat -c '%A %a %U:%G %s %y' -- "$file"
```

The format characters mean: `%A` human-readable permissions such as `-rw-r--r--`, `%a` octal permissions such as `644`, `%U` owner name, `%G` group name, `%s` size in bytes, and `%y` modification time. The `--` protects against a filename beginning with a dash. A typical output line is:

```text
-rw-r--r-- 644 labuser:labuser 4096 2026-11-25 10:14:03.000000000 +0000
```

This output is illustrative. Format details such as fractional seconds vary by coreutils version.

To check whether a file changed size or mtime, capture these values in a baseline and compare later; this complements the hash-based integrity check in [[Bash-IO]]. To find files modified in the last day, use `find "$dir" -xdev -type f -mtime -1`. The `-mtime -1` expression means less than one day since modification. For minute-level precision, use `-mmin -60`.

Ownership matters in security work. A file owned by root but writable by others is a common finding. `stat -c '%U:%G %a'` reveals both. To change ownership safely, use `chown -- root:root "$file"` with an absolute path and explicit user and group; never build the argument from untrusted input.

Symbolic links need special handling. `stat` follows a link by default; `stat -L` is the explicit form. To inspect the link itself, use `stat -c '%F %N' -- "$path"`, which reports the file type and a description including the target. Alternatively, `readlink -- "$path"` prints only the target path. When auditing, treat links as findings rather than silently following them, because a link can point outside the directory being audited.

### A worked metadata check

```bash
#!/usr/bin/env bash
# metadata_check.sh - report owner, mode and mtime for named files
set -euo pipefail
STAT_CMD="$(command -v stat)"

for file in "$@"; do
    if [[ ! -e "$file" ]]; then
        printf 'MISSING %s\n' "$file"
        continue
    fi
    if [[ -L "$file" ]]; then
        printf 'SYMLINK %s -> %s\n' "$file" "$(readlink -- "$file")"
        continue
    fi
    printf '%-22s %s\n' "$file" \
        "$("$STAT_CMD" -c '%U:%G %a %y' -- "$file")"
done
exit 0
```

The loop checks existence with `-e` and detects links with `-L` before reading metadata. Symbolic links are reported separately rather than followed. Each remaining file's owner, group, octal mode, and modification time are printed in one formatted line. Arguments are quoted throughout, so filenames with spaces remain single arguments.

## 9. Directory permissions

Directories use the same permission bits as files, but the meaning differs. Read permission on a directory lets you list its names. Write permission lets you create and remove entries. Execute permission, often called search permission, lets you access a file inside it if you know the name. A directory with mode `711` allows access to known files but not listing, which is a legitimate hardening choice for some lab directories.

A world-writable directory without the sticky bit allows any user to delete any file in it. The sticky bit, shown as a `t` in the permissions string and set with `chmod +t`, restricts deletion to the file's owner and root. The `/tmp` directory uses this arrangement and normally has mode `1777`. When auditing temporary directories, check for the sticky bit as well as the write bit; the script in [[Bash-Conditionals]] focuses on files, while this detail applies to directories.

To create a private working directory, use `install -d -m 700 /var/tmp/labwork`. The `-d` flag tells `install` to create a directory, and `-m 700` gives the owner full access while excluding everyone else. This is safer than `mkdir` followed by `chmod`, because there is no interval in which the directory is world-accessible.

## References

- [GNU Bash Manual, "Bourne Shell Builtins"](https://www.gnu.org/software/bash/manual/bash.html#Bourne-Shell-Builtins) - Free Software Foundation, Bash 5.2, 2022. Accessed 2026-11-25.
- [`mktemp(1)` man page](https://man7.org/linux/man-pages/man1/mktemp.1.html) - GNU Coreutils, current. Accessed 2026-11-25.
- [`install(1)` man page](https://man7.org/linux/man-pages/man1/install.1.html) - GNU Coreutils, current. Accessed 2026-11-25.
- [`umask(2)` man page](https://man7.org/linux/man-pages/man2/umask.2.html) - Linux man-pages project, current. Accessed 2026-11-25.
- [`flock(1)` man page](https://man7.org/linux/man-pages/man1/flock.1.html) - util-linux project, current. Accessed 2026-11-25.
- [CWE-377, "Insecure Temporary File"](https://cwe.mitre.org/data/definitions/377.html) - MITRE, current. Accessed 2026-11-25.
- [CWE-367, "Time-of-check Time-of-use Race Condition"](https://cwe.mitre.org/data/definitions/367.html) - MITRE, current. Accessed 2026-11-25.
- [Linux Documentation Project, "Advanced Bash-Scripting Guide: Temporary Files"](https://tldp.org/LDP/abs/html/chapter14.html) - Mendel Cooper, current. Accessed 2026-11-25.
