---
title: PATH Hijacking
aliases:
  - PATH Hijacking on Linux
  - Privileged Command Search Order
tags:
  - penetration-testing
  - privilege-escalation
  - linux
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# PATH Hijacking

> [!info]+ Key idea
>
> PATH hijacking occurs when a privileged process resolves a command by bare name through a search path that includes a directory a less privileged user can write. The privileged process then executes the user's file with its own authority.

> [!warning]+ Authorization boundary
>
> Test command search order only in an intentionally vulnerable lab. Do not place files in shared production directories, do not intercept real administrative commands, and do not affect systems outside the lab.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, environment values, and output shapes are illustrative and were not executed on a live host.

A command typed without a slash is resolved by searching a list of directories. That list is the PATH environment variable. Interactive users learn this early. Fewer students think about what happens when a root-owned script or service calls a command by bare name. The search path used by that process may differ from the interactive path, and it may include a directory the user controls. If so, the privileged process loads the user's program. This note explains PATH semantics, how privileged processes get their environment, the native checks, and a safe lab demonstration with a harmless marker. [[Writable-Files-and-Directories]] covers the writable directory link; [[Cron-and-Scheduled-Tasks-Linux]] and [[Service-Misconfigurations-Linux]] cover common privileged consumers.

## 1. Fundamentals

### What PATH is

PATH is an environment variable containing a colon-separated list of directories. When a shell or program is asked to run a command by bare name, it tries each directory in order and runs the first executable match. An absolute path such as `/usr/bin/id` skips the search entirely. A relative path such as `./tool` searches only the current directory.

The order matters. A writable directory placed before system directories wins. A writable directory placed last may never be reached if the command exists in a system directory. A tester must read the exact order, not just the presence of a writable directory.

### How a privileged process gets its PATH

An interactive shell inherits PATH from the login environment and may modify it through profile files. A cron job receives a small default PATH unless the table sets one. A systemd service receives a PATH from the manager or from `Environment=` and `EnvironmentFile=` directives. A sudo invocation normally resets the environment to a configured secure path. These differences mean that the PATH visible in a user's shell is not the PATH used by a root job. Never infer one from the other.

### The condition for a path

Three conditions must hold. A privileged process must call a command by bare name. Its search path must include a directory writable by the current identity. The command must not exist earlier in the path, or the earlier version must be absent in the relevant context. When all three hold, the user can supply an executable that the privileged process runs. The effect is the same as editing the privileged program: the process performs its legitimate action using chosen input.

### Safe demonstration principle

The harmless proof is a script that writes a marker file and prints its effective identity. It does not start a shell, read protected files, or contact another host. The marker's owner proves that a privileged context executed it. The machine is restored afterward.

## 2. Core theory

### Name resolution steps

When a program calls `execvp` or a shell resolves a command, the runtime splits PATH into directories. It checks each directory for an executable file with the requested name. It may cache results in some shells. It stops at the first match. If no match exists, it reports command not found. A trailing empty entry in PATH means the current directory, which is especially risky for privileged processes. A dot entry has the same effect.

The search may also consider shell aliases, functions, and built-in commands before PATH. A script started by a non-interactive shell generally does not load interactive aliases. A tester should check what kind of shell executes the job. The command line of the process and the shebang line of the script provide clues.

### Environment inheritance

Child processes inherit environment variables from their parent unless something changes them. sudo resets many variables by default, but a policy can preserve selected ones. Cron sets its own minimal environment. Systemd does not load user profile files; it uses its manager environment and unit directives. A script that calls another script passes the environment along. The tester traces the environment from the privileged process down to the command that uses a bare name.

### Why absolute paths prevent the issue

An absolute path names one file. No search occurs. A privileged program that calls `/usr/bin/tar` cannot be redirected by PATH, though it might still be affected by a writable configuration file or a plugin directory. Absolute paths remove one entire class of influence. They are a simple and durable hardening measure.

### Relationship to Windows search order

Windows has a different search order for executables and dynamic-link libraries. It includes the application directory and system folders, and its behavior depends on registry settings and build version. The conceptual pattern is identical: a privileged process resolves a name through a list of locations, and a writable location can win. [[Unquoted-Service-Paths]] and [[DLL-Search-Order-Issues]] cover the Windows cases.

## 3. Technical internals

### Reading the interactive PATH

```bash
# Illustrative commands. NOT_TESTED on a live host.
echo "$PATH"
printf '%s\n' "$PATH" | tr ':' '\n'
command -v id
type -a id
```

`echo "$PATH"` prints the variable. The `printf` and `tr` combination prints one directory per line, which makes order visible. `command -v id` shows which match would be used. `type -a id` lists all matches known to the shell, including aliases and functions. Expected output is a list of directories and resolved paths. Interpretation asks whether any directory is writable by the current user and whether it precedes the system directory containing the command.

Common errors include a PATH that differs between shell sessions and a command that is a shell builtin. Limitations include hash tables in interactive shells, which can keep using a cached path after PATH changes. Use a fresh shell when comparing.

### Reading a cron or systemd PATH

```bash
# Illustrative commands. NOT_TESTED on a live host.
cat /etc/crontab
crontab -l
systemctl cat lab-task.service
grep -R "PATH\|Environment" /etc/systemd/system/ /etc/cron.d/ 2>/dev/null
```

The system crontab often sets `PATH=/usr/bin:/bin`. A per-user table may set a different value. A service unit may include an `Environment=PATH=...` line or an `EnvironmentFile=`. The `grep` finds these settings. Expected output is a small set of lines. Interpretation identifies the exact search path used by the privileged process and whether it includes a writable directory.

### Finding writable directories in that path

```bash
# Illustrative commands. NOT_TESTED on a live host.
for d in $(printf '%s' "$PATH" | tr ':' '\n'); do
  if [ -w "$d" ]; then echo "WRITABLE $d"; fi
done
ls -ld /usr/local/bin /opt/lab/bin
```

The loop tests each directory for write access for the current user. `ls -ld` shows mode and owner. Expected output is a list of writable entries, which may be none. A directory with mode 0777 is writable. A directory owned by the current user is writable. A directory writable through a group entry also qualifies; `getfacl` confirms it.

### Safe lab demonstration

The lab sets a root cron job's PATH to `/opt/lab/bin:/usr/bin:/bin`. The job calls `lab_report` by bare name. The directory `/opt/lab/bin` is owned by the standard lab user. The harmless replacement script is:

```bash
# Illustrative lab-only script. NOT_TESTED.
#!/bin/sh
# /opt/lab/bin/lab_report
/bin/touch /var/tmp/lab-path-marker
/bin/echo "effective uid: $(/usr/bin/id -u)"
exit 0
```

The script uses absolute paths for its own commands, so it does not depend on the environment it receives. When the root job runs, it resolves `lab_report` in `/opt/lab/bin` and executes the script as root. Expected output is a root-owned marker and an effective user identifier of zero. Interpretation: name resolution chose the user-controlled file, and the privileged context applied to it. Common errors include the command existing in `/usr/bin` earlier in the path, a missing execute bit, or a `noexec` mount. Record whichever applies.

## 4. Practical implementation

### Lab preparation

Use a disposable Linux virtual machine. Create one standard lab account. Configure one root cron job or service that calls a command by bare name with a writable directory early in its PATH. Snapshot the machine. Define the marker path and the allowed change in the lab notebook.

### Step-by-step workflow

1. Record the current identity and PATH.
2. List scheduled jobs and services.
3. Read each job's environment and find the PATH it uses.
4. Identify bare-name commands in scripts and unit files.
5. Check which directories in the search path are writable.
6. Form the hypothesis: this process resolves this name through this writable directory.
7. Validate with the harmless marker script in the lab.
8. Record the PATH, the command name, the chosen file, and the marker owner.
9. Restore the snapshot.

### Expected output and interpretation

Expected output is a PATH list, a resolved command path, and a marker file. A real finding requires all three plus the identity of the privileged consumer. If the marker is owned by the standard user, the process did not run as root; check the job definition. If no marker appears, the command may have resolved elsewhere; record that and stop.

### Common errors

- Using the interactive PATH to predict a cron job. Cron uses its own.
- Forgetting a trailing colon or dot entry in PATH.
- Assuming a writable directory wins when the command exists in an earlier system directory.
- Ignoring shell hash tables in interactive comparisons.
- Treating a missing execute bit as a successful path.

## 5. Advanced practice

### Chaining with writable directories and services

PATH hijacking is one link in a chain. The writable directory is [[Writable-Files-and-Directories]]. The privileged consumer may be [[Cron-and-Scheduled-Tasks-Linux]] or [[Service-Misconfigurations-Linux]]. A complete finding names all three. Remediation can fix the directory permission, the search path, or the bare-name call. Fixing the bare-name call with an absolute path is usually the most durable because it removes the dependency on environment order.

### sudo and secure path

sudo normally resets the environment and uses a secure path. A policy that preserves PATH can reintroduce the issue for delegated commands. Read the Defaults lines as described in [[Sudo-Misconfigurations]]. A lab check prints PATH from inside a harmless delegated script before and after sudo to confirm.

### Dynamic-link library search on Linux

Some programs resolve shared libraries by name using a loader search path that can include variables such as `LD_LIBRARY_PATH`. A privileged program that respects a user-controlled library path has a related issue. [[DLL-Search-Order-Issues]] covers the general pattern, with a focus on Windows. The safe demonstration uses a harmless library that only writes a marker.

### Practice questions for the lab

1. Print the interactive PATH and the PATH of a root cron job. Explain the difference.
2. Identify a bare-name command in a root script and determine which file it resolves to.
3. Find a writable directory in a privileged PATH and explain when it would win.
4. Explain why an absolute path removes this class of issue.
5. Show that a trailing colon in PATH includes the current directory.
6. Describe how you would verify that changing a script to absolute paths removed the path.

## Extended field notes

### Terminology that prevents misreadings

An environment variable is a named value passed to a process at launch. The search path is the ordered list of directories used to resolve a bare command name. A bare-name command contains no slash. An absolute path begins at the filesystem root and contains no search step. A relative path begins with a dot or a name and depends on the working directory. A hash table is a shell cache of command locations that can survive a PATH change in an interactive session. A shebang is the first line of a script that names its interpreter. A drop-in is a small configuration file that changes part of a systemd unit. A control plane is a set of files that decides what a privileged process does. Each term appears in findings and in tool output.

### Worked case: cron with a writable first directory

A lab host has this line in the system crontab: `PATH=/opt/lab/bin:/usr/bin:/bin`. A root job calls `lab_report` by bare name. The directory `/opt/lab/bin` is owned by a standard lab user. The command does not exist in `/usr/bin`. The tester records the crontab line, the script that calls the command, the directory ownership, and the result of `command -v lab_report` under the job's PATH. The harmless replacement writes a marker. When the job runs, the marker is owned by root. The finding names the job environment and the writable directory as two root causes. Remediation sets `PATH=/usr/bin:/bin` in the crontab and moves the lab directory out of the search path. Verification runs the job again and confirms the original report is produced.

### Worked case: sudo preserving the caller environment

A lab sudoers file contains a Defaults line that keeps PATH from the caller. A delegated script calls a helper by bare name. The caller prepends a writable directory to PATH and supplies a harmless helper there. The delegated script runs as root and resolves the helper from that directory. The marker is owned by root. The root cause is the environment preservation policy combined with a bare-name call. Remediation removes PATH from the preserved list and changes the script to use an absolute helper path. [[Sudo-Misconfigurations]] covers the policy side of this chain.

### Worked case: a trailing colon

A privileged script sets `PATH=/usr/bin:/bin:` with a trailing colon. The empty final element means the current working directory. A user creates a harmless file with a command name in a directory where the privileged process runs. The script resolves the command there. The tester records the trailing colon as the root cause. Remediation removes the trailing colon. This case is easy to miss in a quick reading, so include it in every PATH review.

### Troubleshooting the lab

| Symptom | Likely cause | Safe response |
|---|---|---|
| Marker owned by the user | The consumer did not run as root | Read the job identity and retry only if authorized |
| No marker created | Command resolved in an earlier directory | Record the resolved path and stop |
| Permission denied on marker | Read-only mount or mandatory policy | Record the constraint and stop |
| Interactive and job PATH disagree | Different environment sources | Document both and use the job value |
| Cached path persists | Shell hash table | Use a fresh shell for comparison |

### Reporting guidance

A PATH finding needs the exact PATH string, the bare command name, the resolved file path, the writable directory evidence, the privileged consumer, and the marker metadata. State whether the PATH came from a crontab, a service unit, sudo policy, or the caller environment. State whether the command existed elsewhere in the path. Without those details a reviewer cannot judge whether the search would win on a production host.

### Practice questions

1. Explain why an interactive PATH is not evidence for a cron job's PATH.
2. Identify a bare-name command in a lab script and resolve it under two different PATH values.
3. Show that a trailing colon adds the working directory to the search path.
4. Explain how a sudo environment policy can reintroduce the issue.
5. Describe how absolute paths remove the dependency on search order.
6. State the evidence needed to confirm that a remediation worked.

## Additional evidence notes

Record the exact PATH string, the shell or service that supplied it, the bare command name, and the resolved file path in one place. Note whether a shell hash table was in use. Confirm after remediation that the command resolves to the intended system file. A reviewer should be able to reproduce the resolution from the recorded PATH alone.

## Detection

Useful signals include a privileged process executing a binary from a user-writable directory, a script that resolves a command to an unexpected path, a change to a job's PATH setting, and a new executable appearing in a directory that a privileged process searches. `auditd` can watch executions with the resolved path and writes to search directories. File integrity monitoring can detect new files in sensitive search paths. Correlate execution with the job schedule. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Use absolute paths in every script, service unit, and scheduled command. Set an explicit, minimal PATH in cron tables and service units. Remove writable directories from privileged search paths. Keep directories such as `/usr/local/bin` and `/usr/bin` owned by root. Preserve no environment variables in sudo unless a documented need exists. Mount untrusted directories with `noexec` where practical. Review scripts after installation because updates can reintroduce bare-name calls. [[Mitigation-and-Hardening-PE]] gives the full checklist.

## Cleanup

Remove the marker script from the search directory and delete the marker file. Restore the original PATH settings and job definitions from the snapshot. Confirm that the privileged job uses its original command. Keep only approved evidence. Report any unreverted change.

## Summary

PATH hijacking depends on a bare-name call, a search path with a writable directory, and a privileged consumer. Read the PATH used by the job, not the interactive shell. Resolve each bare command with `command -v` and check directory writability. Validate with a harmless marker in the lab and restore the environment.

## References

- [environ(7) — Linux manual page](https://man7.org/linux/man-pages/man7/environ.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [execvp(3) — Linux manual page](https://man7.org/linux/man-pages/man3/execvp.3.html) — Linux man-pages project. Accessed 2026-11-26.
- [crontab(5) — Linux manual page](https://man7.org/linux/man-pages/man5/crontab.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [systemd.service — systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) — freedesktop.org. Accessed 2026-11-26.
- [sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/) — sudo project. Accessed 2026-11-26.
- [mount(8) — Linux manual page](https://man7.org/linux/man-pages/man8/mount.8.html) — Linux man-pages project. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
