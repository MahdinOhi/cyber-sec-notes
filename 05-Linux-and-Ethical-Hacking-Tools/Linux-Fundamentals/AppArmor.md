---
title: AppArmor
aliases:
  - AppArmor profiles
  - Application Armor
tags:
  - linux
  - security
  - mac
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# AppArmor

> [!info]+ Key idea
> AppArmor is a mandatory access control system that confines individual programs with profiles written against file paths, network access, and capabilities. It is the default MAC mechanism on Debian, Ubuntu, and Kali, which makes it the most likely kernel confinement a learner will encounter in a typical Linux lab.

## Fundamentals: path-based confinement

AppArmor was originally developed by Immunix and later maintained by Novell before being merged into the mainline Linux kernel in 2010. Its design goal was usability: where [[SELinux]] attaches labels to objects and requires policy for every type, AppArmor attaches a profile to an executable and describes what that program may do using ordinary pathnames.

A profile is a plain-text file. It lists permissions such as read, write, execute, and lock for specific paths or path patterns, plus rules for network access, capabilities, signals, D-Bus, and mount operations. When a program with a profile runs, the kernel applies that profile to the process for its entire lifetime.

The key distinction is that SELinux policy is label-based while AppArmor policy is path-based. Consider a web server that may read files under `/var/www/html`. In SELinux, those files need the `httpd_sys_content_t` label. In AppArmor, the profile simply contains a rule allowing read access to `/var/www/html/**`. Path-based rules are easier to write and read, but they behave differently when files are renamed or accessed through hard links, because the kernel evaluates the path rather than a persistent label.

AppArmor supports two modes:

- Enforce mode blocks operations not allowed by the profile and logs them.
- Complain mode logs violations but allows them. It is the equivalent of SELinux permissive mode and is used only for profile development.

Profiles that are loaded but have no rules restricting behaviour are sometimes described as unconfined, and processes without any profile simply rely on ordinary discretionary access control.

> [!important]+ Which system is active depends on the distribution
> Debian, Ubuntu, and Kali use AppArmor by default. RHEL, Fedora, CentOS Stream, AlmaLinux, and Rocky Linux use SELinux by default. Running `aa-status` on a default Fedora host returns an error or shows no profiles because AppArmor is not the active LSM. Running `sestatus` on a default Ubuntu host reports SELinux disabled. Understand both systems rather than treating one as universally correct.

## Technical internals: profiles, attachments, and enforcement

### Profile structure

Profiles live in `/etc/apparmor.d/` as plain-text files. A minimal profile looks like this:

```text
#include <tunables/global>

/usr/sbin/labdaemon {
  #include <abstractions/base>
  #include <abstractions/nameservice>

  /etc/labdaemon.conf r,
  /var/lib/labdaemon/** rwk,
  /usr/sbin/labdaemon mr,
  network inet stream,
  capability net_bind_service,
}
```

The first line includes a tunables file defining variables such as `HOME`. The brace-delimited block begins with an attachment, here the exact path `/usr/sbin/labdaemon`. Any process executing that binary attaches to the profile.

Inside the profile:

- `r` permits reading, `w` permits writing, `a` permits append, `k` permits file locking, and `m` permits executable memory mapping.
- `ix` means execute another program and inherit the current profile. `px` means transition to that program's own profile. `ux` means execute unconfined, which is a significant escape hatch and should be rare.
- `network inet stream` permits IPv4 TCP sockets. `network inet6 dgram` permits IPv6 UDP sockets.
- `capability net_bind_service` permits binding to privileged ports.
- The `#include` directives pull in shared rule sets called abstractions, which avoids repeating common rules for every profile.

Rules are separated by commas. A missing comma is a syntax error that prevents profile loading.

### How enforcement works

When a process performs a file or network operation, the kernel calls into the AppArmor LSM. AppArmor resolves the pathname and checks it against the profile rules. If a matching rule exists, the operation proceeds. If not, the kernel denies the operation and emits a denial message through the audit or kernel log subsystem, depending on configuration.

The decision path resembles the following:

```mermaid
flowchart TD
    A["Process performs an operation"] --> B["Kernel calls AppArmor LSM hook"]
    B --> C["Resolve pathname and operation type"]
    C --> D{"Does an attached profile exist"}
    D -->|"No profile"| G["Allow subject to normal permissions"]
    D -->|"Profile present"| E["Match against profile rules"]
    E -->|"Rule allows"| G
    E -->|"Rule denies and mode is enforce"| H["Block and log denial"]
    E -->|"Rule denies and mode is complain"| I["Allow and log warning"]
```

The diagram shows the practical difference between a confined and unconfined process. A process with no profile reaches the allow branch immediately. This is why installing AppArmor packages alone does not improve security: useful profiles must be loaded and attached.

### Profiles, attachments, and process lifetime

A profile attaches at execution time through the `execve` syscall. Once attached, it remains for the life of the process and is inherited by children unless a rule specifies a transition. A process cannot drop its own profile, which is the core mandatory property.

The kernel exposes the active profile through `/proc/1234/attr/current`. Reading this file shows a value such as `/usr/sbin/labdaemon (enforce)` for a confined process or `unconfined` for an unconfined one.

### Policy caching and loading

Human-readable profiles in `/etc/apparmor.d/` are compiled into a binary cache, typically under `/var/cache/apparmor/`, by `apparmor_parser`. The init system loads cached profiles at boot. Editing a source file without running `apparmor_parser -r` leaves the running policy unchanged, which is a frequent source of confusing results.

## Security analysis: attack surface and failure modes

AppArmor confines programs, so it is strongest against exploitation of a service whose legitimate behaviour is well understood. A remote code execution flaw in a web server confined by a profile cannot spawn a shell outside allowed paths, cannot read arbitrary home directories, and cannot open a raw socket unless the profile allows it.

The main failure scenarios are the following.

A profile exists in source form but was never loaded. Detection uses `aa-status` and `apparmor_parser`. Remediation loads it with `sudo apparmor_parser -r /etc/apparmor.d//etc/apparmor.d/usr.local.bin.labdaemon`.

A profile is in complain mode. Detection uses `aa-status` output, which separates profiles into enforce and complain lists. Remediation uses `sudo aa-enforce /etc/apparmor.d//etc/apparmor.d/usr.local.bin.labdaemon` after reviewing recent log entries.

The profile is too permissive. A profile containing `/** rwk,` or `capability sys_admin,` effectively removes confinement. Detection uses manual review of profile files and automated checks against a baseline. Remediation narrows rules and retests the application.

The executable path is writable by an unprivileged user. Because AppArmor matches on path, an attacker who can replace the binary may be able to control which profile attaches or run unconfined code from a different path. Detection uses `ls -l` on the attachment path and audit watches on `/etc/apparmor.d/`. Remediation enforces root ownership and restricts directory write permissions.

A process uses `ux` or `px` transitions to escape. `ux` explicitly executes a target unconfined. Detection is profile review with `grep -R 'ux,' /etc/apparmor.d/`. Remediation replaces `ux` with `px` or `ix` where possible.

> [!warning]+ Authorized practice only
> Build and test profiles in a local Ubuntu 24.04 or Kali 2025.x virtual machine, using a snapshot taken before changes. Use a dummy daemon and synthetic files. Do not disable production profiles to work around an application problem, and never test confinement bypass against systems you do not own or have explicit permission to test.

### Detection of profile tampering

The audit framework can watch profile directories:

```bash
sudo auditctl -w /etc/apparmor.d/ -p wa -k apparmor_profile
sudo auditctl -w /var/cache/apparmor/ -p wa -k apparmor_profile
sudo ausearch -k apparmor_profile -i
```

Any change to a profile should be correlated with a planned configuration change. Unexpected writes are a high-value alert.

## Practical: inspecting and managing AppArmor

Commands assume Ubuntu 24.04 or Kali 2025.x. Most inspection commands need no privileges; loading and changing profiles require root.

### Check overall status

```bash
sudo aa-status
```

Purpose: report whether AppArmor is enabled, how many profiles are loaded, and which profiles are in enforce or complain mode. It also lists processes that are confined. Expected output on a default Ubuntu server includes a count of loaded profiles and a section titled `profiles in enforce mode` containing entries for common services such as `usr.sbin.sshd` in some releases. The exact set varies by release and installed packages.

Common error: the command reports `apparmor module is not loaded` on a system using SELinux or on a container without access to the host LSM. This is expected in those environments.

### Check kernel support

```bash
cat /sys/module/apparmor/parameters/enabled
cat /sys/kernel/security/lsm
```

The first file contains `Y` when AppArmor is enabled. The second lists active LSMs, typically `capability, lockdown, apparmor` on Ubuntu.

### Inspect a process's profile

```bash
PID=1
cat /proc/$PID/attr/current
ps -eZ | head -n 20
```

`ps -eZ` includes an LSM label column on systems where the label is available. An unconfined process shows `unconfined`.

### View denials

```bash
sudo journalctl -k | grep -i apparmor
sudo dmesg | grep -i 'apparmor="DENIED"'
sudo ausearch -m AVC,USER_AVC -ts recent | grep -i apparmor
```

AppArmor denials may appear in the kernel ring buffer or in audit logs depending on configuration. A denial line contains `apparmor="DENIED"`, `operation=`, `name=`, `pid=`, and `profile=`. These fields tell you which rule is missing.

### Generate a profile interactively

Use a disposable lab daemon, not a production service:

```bash
sudo aa-genprof /usr/local/bin/labdaemon
```

The tool puts the profile in complain mode, asks you to exercise the program in another terminal, then analyses the log and proposes rules. The workflow is:

1. Start `aa-genprof` in one terminal.
2. Run the lab program and exercise its normal functions in another terminal.
3. Return to `aa-genprof` and press `S` to scan the log.
4. Review each proposed rule and accept or deny it.
5. Finish and apply the profile.

After generation, refine with:

```bash
sudo aa-logprof
```

`aa-logprof` reads new denials and suggests updates. Review every suggestion carefully; accepting everything can create overly broad rules.

### Manually load and enforce a profile

```bash
sudo apparmor_parser -r /etc/apparmor.d/usr.local.bin.labdaemon
sudo aa-enforce /etc/apparmor.d/usr.local.bin.labdaemon
sudo aa-status | grep labdaemon
```

The `-r` flag replaces an existing profile with the recompiled version. `aa-enforce` switches a complain-mode profile into enforce mode. The final command verifies the result.

Common error: `apparmor_parser` reports a syntax failure. Run `sudo apparmor_parser -Q /etc/apparmor.d/usr.local.bin.labdaemon` for a syntax-only check, which does not load anything.

### Test confinement

With an enforcing profile that allows reading `/etc/labdaemon.conf` but no other files:

```bash
sudo -u nobody cat /etc/labdaemon.conf
cat /proc/self/attr/current
```

A confined program attempting to read a path outside its profile receives a permission error, and a denial appears in `journalctl -k`. The unconfined shell in which these commands run can still read the file if ordinary permissions allow it, which illustrates that AppArmor follows the process, not the user.

> [!tip]+ Use complain mode first
> Start new profiles in complain mode, collect denials during realistic use, then switch to enforce mode only after the denial list is empty or every remaining denial is understood.

## Advanced: abstractions, profiles for containers, and automation

AppArmor scales through abstractions and variables. The `#include <abstractions/base>` line grants common rules such as access to shared libraries, locale files, and `/dev/null`. Other abstractions cover networking, name service, authentication, and desktop features. Reusing them reduces profile size and avoids repeating delicate rules.

Container runtimes integrate AppArmor through a profile applied to container processes. Docker ships a default profile named `docker-default`. Inspect it with `docker inspect` on the host and `cat /proc/1/attr/current` inside the container. Kubernetes allows AppArmor profiles to be requested in pod specifications on clusters configured to support it.

Automation of status checks is straightforward:

```bash
sudo aa-status --json 2>/dev/null || sudo aa-status
```

Not all releases support JSON output. Where it is available, feed the result into a configuration-management check that alerts when an expected profile is missing or in complain mode.

### Trade-offs and limits

AppArmor is easier to adopt than SELinux but has limits. Path-based rules can be bypassed when a file is reached through a different pathname, for example a bind mount or a hard link, because the check depends on the path string rather than a persistent label. Mount namespaces can change what a pathname resolves to. AppArmor also does not provide multi-level security and is not designed for the high-assurance labelling that MLS policies require.

Performance overhead is small for common operations, since the path match is implemented efficiently in the kernel. The larger operational cost is profile maintenance when applications add new files or sockets.

## Summary

AppArmor confines programs through plain-text profiles that describe permitted paths, network families, and capabilities. It is path-based, in contrast with the label-based model of [[SELinux]], and it is the default mandatory access control system on Debian, Ubuntu, and Kali. Check state with `aa-status`, inspect a process with `/proc/1234/attr/current`, read denials with `journalctl -k` or `ausearch`, develop profiles with `aa-genprof` and `aa-logprof`, and load them with `apparmor_parser -r`. Keep profiles in enforce mode, review `ux` transitions and broad rules, and monitor `/etc/apparmor.d/` with audit watches.

## Worked example: confine a lab script step by step

A small script makes profile development easy to observe. Create it in a lab directory owned by root:

```bash
sudo install -d -m 755 /usr/local/lib/lab
sudo tee /usr/local/lib/lab/report.sh > /dev/null <<'EOF'
#!/bin/sh
cat /etc/hostname
date
EOF
sudo chmod 755 /usr/local/lib/lab/report.sh
```

Generate a profile in complain mode:

```bash
sudo aa-genprof /usr/local/lib/lab/report.sh
```

While `aa-genprof` is running, execute the script in another terminal:

```bash
sudo /usr/local/lib/lab/report.sh
```

Return to `aa-genprof`, scan the log, and accept the proposed rules for `/etc/hostname` and `/usr/bin/date`. Then enforce and verify:

```bash
sudo aa-enforce /etc/apparmor.d/usr.local.lib.lab.report.sh
sudo aa-status | grep report
cat /proc/$(pgrep -n report.sh 2>/dev/null || echo 1)/attr/current 2>/dev/null
```

The process should show the profile name with `(enforce)`. To test confinement, add a line to the script that reads `/etc/shadow` and run it again. Enforce mode blocks the read and produces a denial in `journalctl -k`.

## Troubleshooting profile problems

The profile is in complain mode unexpectedly. Check `aa-status` and run `sudo aa-enforce` on the profile path. Complain mode is a development state, not a deployed state.

The source file changed but behaviour did not. Reload it with `sudo apparmor_parser -r /etc/apparmor.d/usr.local.bin.labdaemon`. Editing `/etc/apparmor.d/` does not change the running policy by itself.

A denial appears for a path the profile appears to allow. Check for a symlink or bind mount that changes the resolved pathname, because AppArmor matches paths. Also confirm that the profile attached at all by reading `/proc/1234/attr/current`.

The executable is writable by a non-root user. Fix ownership and permissions, because path-based confinement assumes a trusted attachment point.

> [!note]+ Distribution differences
> Ubuntu 24.04 and Kali 2025.x load AppArmor profiles at boot and show them with `aa-status`. Fedora and RHEL use SELinux instead; AppArmor may be installed but inactive. Check `cat /sys/kernel/security/lsm` to see which module is actually active.

## References

- [AppArmor documentation](https://documentation.ubuntu.com/apparmor/en/latest/) — Canonical and AppArmor contributors, current. Accessed 2026-11-25.
- [Ubuntu Server AppArmor guide](https://documentation.ubuntu.com/server/how-to/security/apparmor/) — Canonical, current. Accessed 2026-11-25.
- [AppArmor man page](https://man7.org/linux/man-pages/man8/apparmor.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [apparmor_parser man page](https://man7.org/linux/man-pages/man8/apparmor_parser.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [aa-status man page](https://man7.org/linux/man-pages/man8/aa-status.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux kernel AppArmor documentation](https://docs.kernel.org/security/apparmor.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [Docker AppArmor documentation](https://docs.docker.com/engine/security/apparmor/) — Docker, current. Accessed 2026-11-25.
- [Debian AppArmor wiki](https://wiki.debian.org/AppArmor) — Debian Project, current. Accessed 2026-11-25.
