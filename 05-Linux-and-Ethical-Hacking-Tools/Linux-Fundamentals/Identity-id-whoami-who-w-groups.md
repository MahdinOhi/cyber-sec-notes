---
title: Identity Commands - id, whoami, who, w, groups
aliases:
  - id command
  - whoami command
  - who command
  - w command
  - groups command
tags:
  - linux
  - command-reference
  - identity
  - users
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Identity Commands: id, whoami, who, w, groups

> [!info]+ Key idea
>
> `id` reports a user's numeric identifiers and group memberships, `whoami` prints the effective username, `groups` lists group names, `who` lists login sessions, and `w` adds what each session is doing. They answer "who am I?" and "who else is on this machine?"

Linux identifies accounts by numbers rather than names. A UID (user identifier) is the number that represents a user to the kernel, and a GID (group identifier) does the same for a group. The kernel uses these numbers for permission checks; names are a convenience provided by files such as `/etc/passwd` and `/etc/group`. A process has a real UID and an effective UID: the real one identifies who started the process, and the effective one is used for permission checks. They differ when a program changes privileges, for example a set-user-ID binary or a process using sudo.

These commands read that identity information from different places. `id` and `groups` consult the user and group databases (and can show numeric values), `whoami` reports the effective user, and `who` and `w` read the utmp/wtmp login records maintained by the system.

```mermaid
flowchart TD
    K["Kernel process credentials"] --> ID["id and whoami"]
    DB["User and group databases"] --> GR["groups"]
    LOG["Login records"] --> WHO["who and w"]
```

The diagram distinguishes kernel credentials, account databases, and login records. A mismatch between them can reveal a stale login record or a privilege change.

---

## id

Purpose. `id` prints a user's identity: the UID, GID, and the groups the user belongs to. It can report identity for the current user or for a named user, and can show numeric identifiers instead of names. It is a routine check before permission or privilege work.

Syntax.

```text
id [OPTION]... [USER]
```

Important options.

- `-u` / `--user`: print only the effective UID.
- `-g` / `--group`: print only the effective GID.
- `-G` / `--groups`: print all group IDs, including supplementary groups.
- `-n` / `--name`: with `-u`, `-g`, or `-G`, print the name instead of the number.
- `-r` / `--real`: with `-u`, `-g`, or `-G`, use the real identifier instead of the effective one.
- `-z` / `--zero`: separate output items with NUL bytes instead of spaces, for safe scripting.
- `-Z` / `--context`: on SELinux systems, print the security context.
- `--help`, `--version`: GNU options for help and version.

Arguments. An optional username. With no argument, `id` reports on the current process.

Privileges. No special privileges. Information about any local user is generally readable.

Expected output (illustrative). A typical output looks like:

```text
uid=1000(student) gid=1000(student) groups=1000(student),27(sudo),100(users)
```

This user has UID and primary GID 1000 and is also a member of the `sudo` and `users` groups. A root user shows `uid=0(root) gid=0(root) groups=0(root)`.

Practical examples.

```bash
id
id student
id -u
id -un
id -G
id -Gn
id -ur
id -u -z
```

The `id -u` form is widely used in scripts to test for root, for example `[ "$(id -u)" -eq 0 ] && echo 'running as root'`. The `-n` variants print names, which are easier for humans but less stable in scripts.

Common errors.

- `id: 'username': no such user`: the account does not exist locally, or it comes from a network directory that is unavailable.
- Confusing primary and supplementary groups: the GID is the primary group written into new files; the groups list also includes supplementary memberships.
- Forgetting `-n` and expecting names: the default is to show numbers with names in parentheses for `id` itself, but `-u` alone prints a bare number.
- Expecting a change after `newgrp` in a parent shell: the change affects only the current process and its children.

Security implications. `id` reveals privilege level and group memberships, which determine what a user can access. Attackers run `id` immediately after gaining access to learn whether they are root and which groups might help them escalate, for example membership in `sudo`, `docker`, or `adm`. Defenders use the same command to verify that an account has only the groups it needs. Group membership in `docker` or `lxd` is effectively root-equivalent on many systems because those groups can interact with the host. Be careful not to over-share `id` output in reports if it reveals internal account structure.

Verification. Cross-check with `whoami` for the effective name and `groups` for group names. Inspect `/etc/passwd` and `/etc/group` for the source data, or use `getent passwd USERNAME` when directory services are involved. For the real versus effective UID, compare `id -u` and `id -ur`.

Related commands. `whoami` prints the effective username. `groups` lists group names. `getent` queries name-service databases. `su` switches user. `sudo` runs a command with elevated privileges. `stat -c '%u %g' file` shows the numeric owner of a file for comparison.

Implementation differences. POSIX specifies `id` with `-u`, `-g`, `-G`, and `-n` in combination with `-r` is not part of POSIX. GNU `id` supports `-r`, `-z`, `-Z`, and long options. BSD `id` supports `-u`, `-g`, `-G`, `-n`, and `-r` on macOS with largely the same meaning. BusyBox `id` supports `-u`, `-g`, `-G`, and `-n` in typical builds but not `-Z`. The parentheses format in default output is consistent across mainstream implementations.

---

## whoami

Purpose. `whoami` prints the username associated with the effective user ID of the current process. It answers "who does the system think I am right now?", which may differ from the account you originally logged in as if you have used `sudo` or a set-user-ID program.

Syntax.

```text
whoami [OPTION]
```

Important options.

- `--help`: display help (GNU).
- `--version`: display version information (GNU).

The command has no other options in GNU coreutils. It is equivalent to `id -un`.

Arguments. None.

Privileges. No special privileges.

Expected output (illustrative). A single line with the username:

```text
student
```

After `sudo whoami`, the output would be `root`, demonstrating the effective user change.

Practical examples.

```bash
whoami
sudo whoami
whoami > /tmp/current-user.txt
if [ "$(whoami)" = 'root' ]; then echo 'privileged'; fi
```

The `sudo whoami` test is a quick way to confirm sudo works and to see the effective user under elevation. In scripts, `id -u` is often preferred because numeric comparison is more robust.

Common errors.

- Expecting the login name: `whoami` reports the effective user, so under sudo it prints `root`, not your original account. Use `logname` for the original login name where available.
- `whoami: command not found` on minimal systems: BusyBox provides it in many builds, but if absent use `id -un`.
- Confusing it with `who`: `whoami` is about the current process; `who` lists sessions.
- Using its output for security decisions without understanding effective versus real identity.

Security implications. `whoami` is a quick privilege check used by both defenders and attackers. A script that runs as root can verify its context with it, and an attacker uses it to confirm successful privilege escalation. Because it reflects the effective UID, it can expose the use of elevated privileges in logs or screen recordings. It reveals little beyond what `id` shows, so it is not a sensitive command, but its output should be interpreted alongside group membership for a complete picture.

Verification. Compare with `id -un` and `id -urn` for effective and real user names. Check `echo "$USER"` as a weaker alternative, noting that environment variables can be changed by a user and are not authoritative. Inspect `/proc/self/status` for `Uid:` and `Gid:` lines.

Related commands. `id` for full identity details. `groups` for group names. `logname` for the original login name. `who` and `w` for sessions. `su` and `sudo` for changing effective user.

Implementation differences. GNU coreutils `whoami` accepts `--help` and `--version` only. BSD `whoami` is similar and also minimal. BusyBox `whoami` exists in most builds. On systems without it, `id -un` is the portable replacement. The output is always a bare username with no decoration.

---

## who

Purpose. `who` displays information about users currently logged into the system. It reads the login records (traditionally utmp) and shows each active session with the username, terminal, login time, and remote host where applicable.

Syntax.

```text
who [OPTION]... [FILE | ARG1 ARG2]
```

Important options.

- `-a` / `--all`: show all information, including idle time, process ID, and host.
- `-b` / `--boot`: show the time of the last system boot.
- `-H` / `--heading`: print a header line above the output.
- `-l` / `--login`: show only login processes.
- `-m`: show only information about the current terminal.
- `-q` / `--count`: show only usernames and a count of logged-in users.
- `-r` / `--runlevel`: show the current runlevel, a legacy option.
- `-s` / `--short`: use the short format, which is the default.
- `-u` / `--users`: show idle time and process ID.
- `-w` / `--message`: show whether the user's terminal is writable, indicated by `+`, `-`, or `?`.
- `FILE`: read from an alternative login record file, for example a rotated wtmp file.

Arguments. Normally none. With two arguments, GNU `who` treats them as `who ARG1 ARG2` compatibility for the old `who am i` form.

Privileges. No special privileges for reading login records.

Expected output (illustrative). A short listing looks like:

```text
student  pts/0        2026-11-25 09:10 (192.168.56.10)
student  pts/1        2026-11-25 09:30 (192.168.56.10)
```

Each line is a login session, not necessarily a distinct person. A single user may have several sessions, and one person may use several accounts.

Practical examples.

```bash
who
who -aH
who -b
who -q
who am i
who -u
```

The `who am i` form is a historical compatibility feature that reports the current session. `who -b` is useful for establishing boot time in a timeline.

Common errors.

- `who: cannot open /var/run/utmp`: the login record file is missing or unreadable, which is common in containers where there are no login sessions.
- Expecting process information by default: use `-u` or `-a`.
- Misreading multiple lines as multiple people: they are sessions.
- Confusing `who` with `w`: `w` adds the current command each session is running.
- Stale entries after an unclean disconnect: login records may linger until cleaned by the system.

Security implications. `who` reveals who is logged in and from where, which helps detect unexpected access. An unfamiliar remote address in the output may indicate a compromised account, though addresses can be spoofed or relayed. Attackers use `who` to see whether an administrator is active before acting, a technique known as "living off the land". Remote login source addresses are useful evidence but should be corroborated with authentication logs from `journalctl` or `/var/log/auth.log`. In labs, check `who` before and after a test SSH login to confirm the record appears.

Verification. Cross-check with `w` for the same sessions plus activity, and with `last` for historical logins. Compare boot time from `who -b` with `uptime -s`. On systemd systems, `loginctl list-sessions` provides a modern view.

Related commands. `w` for detailed session activity. `last` for login history. `loginctl` for systemd sessions. `finger` on systems that provide it. `users` for a simple list of names. `uptime -s` for boot time.

Implementation differences. POSIX specifies `who` with `-a`, `-b`, `-d`, `-H`, `-l`, `-m`, `-q`, `-r`, `-s`, `-t`, `-u`, and `-w`. GNU supports these plus long options. BSD `who` supports many of the same flags but the output of `-a` and the handling of the two-argument compatibility form differ. BusyBox `who` supports a small subset, often `-a`, `-H`, `-q`, and `-u`. In containers, `who` may show nothing because no utmp records are created.

---

## w

Purpose. `w` shows who is logged in and what each session is currently doing. It combines the session list from `who` with the running process information from `ps` and adds idle time and CPU usage. It is the richer interactive answer to "who is on the system right now?".

Syntax.

```text
w [OPTION]... [USER]
```

Important options.

- `-h` / `--no-header`: omit the header lines.
- `-u` / `--no-current`: omit the header that shows the current time, uptime, and load average.
- `-s` / `--short`: use the short format, omitting login time and idle time.
- `-f` / `--from`: show or hide the remote host field, depending on implementation. In GNU `w` it toggles the from column; check local help.
- `-i` / `--ip-addr`: show IP addresses instead of hostnames in the from field, where supported.
- `-o` / `--old-style`: use the old output format that includes idle time.
- `USER`: show only sessions belonging to that user.

Arguments. An optional username.

Privileges. No special privileges for listing sessions, though process details for other users may be limited.

Expected output (illustrative). A header followed by session lines:

```text
 10:05:12 up  3:40,  2 users,  load average: 0.12, 0.09, 0.07
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
student  pts/0    192.168.56.10    09:10    1:20   0.12s  0.02s bash
student  pts/1    192.168.56.10    09:30    0.00s  0.08s  0.01s w
```

JCPU is the CPU time used by all processes on that terminal, and PCPU is the CPU time used by the current process. The WHAT column shows the command currently running.

Practical examples.

```bash
w
w student
w -h
w -i
w -s
```

The `w -i` form is useful in labs without DNS, where resolving hostnames would slow the output or produce misleading names.

Common errors.

- `w: command not found`: install the `procps` package.
- No output in a container: there may be no login sessions recorded.
- The WHAT column showing `w` itself: the command lists its own process for the current session, which is expected.
- Idle time showing `?m`: the terminal's idle time could not be determined, common in some pseudo-terminals.
- Confusing JCPU and PCPU: JCPU covers all processes attached to the terminal, PCPU only the current one.

Security implications. `w` is a dual-use information command. It helps administrators see whether a session is active before making changes, and it helps defenders spot a session running suspicious commands. Attackers use it for situational awareness, for example to check whether an administrator is watching. The WHAT column may reveal sensitive command lines, so avoid sharing `w` output from production systems. Remote addresses are useful evidence but should be corroborated with authentication logs. In a lab, run a long command in one terminal and observe how `w` reports it from another.

Verification. Cross-check the session list with `who` and the process details with `ps -t TTY`. Confirm load average with `uptime`. Check remote addresses against SSH logs in `journalctl -u ssh`.

Related commands. `who` for the basic session list. `last` for historical logins. `ps` and `top` for process details. `loginctl` for systemd sessions. `finger` for user information on systems that support it.

Implementation differences. GNU `w` from procps supports `-h`, `-u`, `-s`, `-f`, `-i`, and `-o`. BSD `w` has a different option set, often `-h`, `-n`, `-i`, and `-w`, and its columns include a different idle-time format. BusyBox `w` supports `-h`, `-f`, `-l`, `-s`, and `-u` in many builds, with `-l` being the equivalent of GNU's long format. The exact column layout varies, so avoid strict parsing.

---

## groups

Purpose. `groups` prints the names of the groups a user belongs to. It is a simpler, name-oriented alternative to `id -Gn` and is handy for checking whether an account has a group that grants access to a device, file, or privileged operation.

Syntax.

```text
groups [OPTION]... [USER]...
```

Important options.

- `--help`: display help (GNU).
- `--version`: display version information (GNU).

With no options, `groups` has no filtering flags; it simply lists group names for the requested users.

Arguments. Zero or more usernames. With no argument, it reports for the current process.

Privileges. No special privileges. Group information for local users is generally readable.

Expected output (illustrative). A single line of space-separated names:

```text
student sudo users
```

The first group listed is the primary group; the rest are supplementary groups.

Practical examples.

```bash
groups
groups student
id -Gn
getent group sudo
```

The last command shows the members of the `sudo` group from the group database, which is a useful cross-check when directory services are involved.

Common errors.

- `groups: 'username': no such user`: the account does not exist locally or in the configured directory service.
- Expecting numeric IDs: `groups` prints names; use `id -G` for numbers.
- Assuming group changes take effect in existing sessions: membership changes apply to new logins, or after `newgrp` in the current shell.
- Confusing the primary group with the first name: the first name is indeed the primary group by default output order, but scripts should use `id -g` for clarity.

Security implications. Group membership is a major determinant of access. Membership in administrative groups such as `sudo`, `wheel`, `adm`, `docker`, or `lxd` can grant full or near-full control of the host. Attackers check group membership to plan privilege escalation, and defenders audit it to enforce least privilege. Adding a user to a privileged group is a sensitive change that should be logged and reviewed. In labs, verify which groups a new test account receives and remove unnecessary ones.

Verification. Cross-check with `id -Gn` for names and `id -G` for numeric IDs. Inspect `/etc/group` or use `getent group` for the authoritative membership list. After changing membership, start a new login session and run `groups` again to confirm the change took effect.

Related commands. `id` for full identity including numeric IDs. `whoami` for the effective username. `getent` for querying group databases. `usermod -aG` for adding a user to a group, covered in [[User-Management-Commands]]. `newgrp` for switching the primary group in a session.

Implementation differences. GNU `groups` accepts only `--help` and `--version`. BSD `groups` is similarly minimal. BusyBox `groups` exists in most builds. On some systems `groups USER` is implemented by calling `id -Gn USER` internally, so output is identical. The `id -Gn` form is the most portable replacement.

---

## Cross-cutting notes for this group

Effective versus real identity. `whoami` and `id -u` show the effective user used for permission checks, while `id -ur` shows the real user. Under `sudo` they differ. Understanding this explains why a program can act as root while your login session remains a normal user.

Sessions versus users. `who` and `w` list login sessions, not distinct people. One account can have several sessions, and one person may use several accounts. Count sessions with `who -q` when you need a quick number.

Sources of truth. Kernel credentials (`id`, `whoami`) are authoritative for the current process. Account databases (`/etc/passwd`, `/etc/group`, `getent`) are authoritative for configuration. Login records (`who`, `w`, `last`) describe sessions and can be stale. Cross-check when something looks inconsistent.

Authorized-lab framing. These commands are read-only and safe anywhere. The security interpretations assume a host you own or are authorized to assess. In labs, practise by creating a test account, logging in as it, and comparing the output of all five commands before and after using `su` or `sudo`.

## Related commands

- [[User-Management-Commands]] for creating accounts and changing group membership.
- [[Permission-Commands]] for the access checks that UID and GID drive.
- [[System-Info-uname-hostnamectl-uptime-free-df-du]] for the user counts shown by `uptime`.
- [[Process-Info-top-htop-ps-lsof-vmstat-iostat-dmesg]] for the process data behind `w`.

## References

- [GNU Coreutils Manual: id invocation](https://www.gnu.org/software/coreutils/manual/html_node/id-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: whoami invocation](https://www.gnu.org/software/coreutils/manual/html_node/whoami-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: who invocation](https://www.gnu.org/software/coreutils/manual/html_node/who-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [procps-ng w(1) manual page](https://man7.org/linux/man-pages/man1/w.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: groups invocation](https://www.gnu.org/software/coreutils/manual/html_node/groups-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [POSIX specification: id](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/id.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [Linux man-pages: credentials(7)](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux man-pages: passwd(5)](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
