---
title: Linux Security Configuration
aliases:
  - Linux Host Hardening Configuration
  - Linux /etc Security Settings
tags:
  - system-security
  - secure-configuration
  - linux
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Linux Security Configuration

> [!info]+ Key idea
>
> Linux stores most host security settings as plain text under `/etc`. This note explains the core files: `/etc/login.defs`, the PAM stack in `/etc/pam.d`, `/etc/security/limits.conf`, sysctl configuration, and mount options in `/etc/fstab`. Each is shown with an insecure value, a secure replacement, and the command that verifies the effective result.

## Version assumptions

This note assumes Ubuntu 24.04 LTS with systemd 255, glibc 2.39, Linux PAM 1.5.3, and a 6.x kernel. RHEL 9 and Rocky Linux 9 place some files differently: password quality rules live in `/etc/security/pwquality.conf` on both, but PAM stack file names differ, and SELinux replaces AppArmor. Confirm versions before copying any value:

```bash
cat /etc/os-release
pam --version 2>/dev/null || dpkg -l libpam-runtime | tail -n 1
uname -r
```

> [!warning]+ Options differ by version
>
> `pam_tally2` was removed in PAM 1.4 and replaced by `pam_faillock`; Ubuntu 24.04 has no `pam_tally2`. The `Protocol` directive no longer exists in OpenSSH 9.x. Do not copy configuration from older tutorials without checking the installed version.

## The map of Linux configuration files

| File | Controls | Consumed by |
|---|---|---|
| `/etc/login.defs` | Password ageing, UID ranges, home directory mode | `useradd`, `chage`, login tools |
| `/etc/pam.d/*` | Authentication, password quality, account limits, session setup | PAM-aware services |
| `/etc/security/limits.conf` | Per-user resource limits | `pam_limits` during session open |
| `/etc/sysctl.conf`, `/etc/sysctl.d/*.conf` | Kernel and network parameters | `systemd-sysctl` at boot, `sysctl -p` |
| `/etc/fstab` | Filesystems and mount options | `mount`, systemd mount units |
| `/etc/sudoers`, `/etc/sudoers.d/*` | Privilege escalation | `sudo` |
| `/etc/ssh/sshd_config` | Remote access | SSH daemon |

The diagram shows how login triggers these files in order.

```mermaid
flowchart TD
    L["User login attempt"] --> P["Service reads /etc/pam.d/ stack"]
    P --> A["auth phase: verify identity"]
    P --> AC["account phase: expiry and access rules"]
    P --> PW["password phase: quality and history"]
    P --> SE["session phase: limits from limits.conf"]
    A --> LD["login.defs supplies defaults for age and uid"]
    SE --> LM["pam_limits applies limits.conf"]
    SE --> FS["Mount options in fstab govern file execution"]
    SE --> SY["sysctl values govern kernel behaviour"]
    A --> RES["Authenticated session"]
    AC --> RES
    PW --> RES
```

The important detail is that PAM phases are ordered and each phase can deny the login. A weak link in any phase undermines the others. [[Authentication-Configuration]] explains the PAM stack in full detail.

## 1. /etc/login.defs

This file supplies defaults used when accounts are created and when passwords are aged. It does not enforce password complexity; that is PAM's job.

INSECURE example, permissive ageing on Ubuntu 24.04:

```text
# Insecure /etc/login.defs values
PASS_MAX_DAYS   99999
PASS_MIN_DAYS   0
PASS_WARN_AGE   7
ENCRYPT_METHOD  DES
UMASK           022
```

SECURE replacement:

```text
# Secure /etc/login.defs values
PASS_MAX_DAYS   90
PASS_MIN_DAYS   1
PASS_WARN_AGE   14
ENCRYPT_METHOD  SHA512
UMASK           027
```

What changed and why:

- `PASS_MAX_DAYS 90` forces password rotation at most every 90 days. The value applies to new accounts and to `chage` defaults.
- `PASS_MIN_DAYS 1` prevents a user from immediately rotating a password back to a previous one in quick succession.
- `PASS_WARN_AGE 14` gives two weeks of warning before expiry.
- `ENCRYPT_METHOD SHA512` selects a modern salted hash. DES and MD5 are obsolete; modern systems use SHA-512 or yescrypt depending on version.
- `UMASK 027` makes new files default to owner read/write, group read, and nothing for others, instead of the permissive `022`.

Required privileges: root. Apply: edit with a text editor; no daemon rereads this file, so existing accounts are not retroactively changed. Verify:

```bash
grep -E 'PASS_MAX_DAYS|PASS_MIN_DAYS|PASS_WARN_AGE|ENCRYPT_METHOD|UMASK' /etc/login.defs
chage -l labuser
```

Common errors: assuming the file changes existing users; it does not. Use `chage -M 90 labuser` for an existing account. On Debian-family systems, password length is controlled by PAM, not by a `PASS_MIN_LEN` in this file.

> [!note+] Modern password guidance
>
> NIST SP 800-63B now discourages arbitrary periodic rotation and emphasises length, screening against breached passwords, and MFA. Mandatory 90-day rotation remains common in baselines and compliance regimes. [[Password-Policies]] explains the tension and gives the current NIST advice.

## 2. The PAM stack in /etc/pam.d

PAM (Pluggable Authentication Modules) is a framework that lets applications delegate authentication, account, password, and session checks to configurable stacks. Each service has a file under `/etc/pam.d`, and each line has the form `type control module arguments`.

INSECURE example, a common-password file that ignores quality and history:

```text
# Insecure /etc/pam.d/common-password
password  required  pam_unix.so sha512
```

SECURE replacement on Ubuntu 24.04:

```text
# Secure /etc/pam.d/common-password
password  requisite  pam_pwquality.so retry=3 minlen=14 ucredit=-1 lcredit=-1 dcredit=-1 ocredit=-1
password  required   pam_pwhistory.so remember=5 enforce_for_root
password  [success=1 default=ignore]  pam_unix.so obscure use_authtok try_first_pass sha512 remember=5
password  requisite  pam_deny.so
password  required   pam_permit.so
```

What changed and why:

- `pam_pwquality` checks length and character classes. `minlen=14` sets a 14-character minimum; negative credit values require at least one of each class. `retry=3` allows three attempts.
- `pam_pwhistory remember=5` blocks reuse of the last five passwords, and `enforce_for_root` applies the rule to root too.
- `pam_unix` with `use_authtok` accepts the password validated by the previous modules instead of prompting again. `sha512` selects the hash.
- `pam_deny` and `pam_permit` form the standard tail that fails closed if earlier modules did not produce a result.

Other important stack files:

- `/etc/pam.d/common-auth` handles authentication and is where `pam_faillock` is added for lockout.
- `/etc/pam.d/common-account` checks account expiry and access.
- `/etc/pam.d/common-session` is where `pam_limits` and `pam_systemd` run.

Verify stack behavior with `pamtester` if installed, or by testing a real login in a lab. Common error: misordering `use_authtok`, which causes prompts to appear twice or quality checks to be skipped. [[Authentication-Configuration]] covers the four phases and control flags in depth.

## 3. /etc/security/limits.conf

This file sets resource limits applied by `pam_limits` when a session opens. Limits prevent a single runaway process from exhausting the host.

INSECURE example, no practical limits:

```text
# Insecure: effectively unrestricted
*  soft  nofile  1024
*  hard  nofile  1048576
```

SECURE replacement:

```text
# Secure: bounded limits for all users, tighter for services
*          soft  nofile      4096
*          hard  nofile      65536
*          soft  nproc       2048
*          hard  nproc       8192
labuser    hard  core        0
@labgroup  hard  fsize       1048576
```

What changed and why:

- `nofile` caps open file descriptors. A low hard limit prevents file-descriptor exhaustion attacks.
- `nproc` caps processes, limiting fork bombs. Note that `nproc` in limits.conf is per-user, while systemd uses `TasksMax` per unit.
- `core 0` disables core dumps for `labuser`, which can contain secrets in memory.
- `fsize` caps file size in 1 KB blocks for the `labgroup` group, indicated by the `@` prefix.

Required privileges: root. Apply: changes take effect for new sessions only. Verify with `ulimit -a` in a new login session or `prlimit --pid $$`. Common error: expecting changes to affect an already-running service; restart it.

> [!note]+ systemd overrides
>
> On systemd hosts, service processes are also governed by unit directives such as `LimitNOFILE` and `TasksMax`. A value in limits.conf may be superseded for services. See [[Service-Configuration]].

## 4. sysctl configuration

sysctl sets kernel parameters at runtime. Persistent values live in `/etc/sysctl.conf` and files under `/etc/sysctl.d/`, read in lexical order.

INSECURE example, a host that forwards traffic and accepts spoofed routing information:

```text
# Insecure /etc/sysctl.d/99-lab.conf
net.ipv4.ip_forward = 1
net.ipv4.conf.all.accept_redirects = 1
net.ipv4.conf.all.accept_source_route = 1
net.ipv4.conf.all.rp_filter = 0
```

SECURE replacement:

```text
# Secure /etc/sysctl.d/99-lab-security.conf
net.ipv4.ip_forward = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv4.conf.all.rp_filter = 1
net.ipv4.tcp_syncookies = 1
net.ipv4.conf.all.log_martians = 1
kernel.randomize_va_space = 2
kernel.dmesg_restrict = 1
fs.protected_symlinks = 1
fs.protected_hardlinks = 1
```

What changed and why:

- `ip_forward = 0` stops the host acting as a router unless it is intentionally one.
- Disabled redirects and source routing prevent an attacker from steering traffic through themselves.
- `rp_filter = 1` drops packets with source addresses that do not match the arrival interface.
- `tcp_syncookies` resists SYN floods; `log_martians` records impossible source addresses for investigation.
- `dmesg_restrict` limits kernel log access to privileged users.

Required privileges: root. Apply with `sudo sysctl --system`. Verify with `sysctl net.ipv4.ip_forward`. Common error: a later-numbered file overriding your values. Use a high sort number and check effective values. [[Network-Configuration]] covers network sysctls in full.

## 5. /etc/fstab mount options

Mount options control what operations are permitted on a filesystem. They are a powerful defense because they apply regardless of file permissions.

INSECURE example, a writable, executable /tmp and world-writable home mount:

```text
# Insecure /etc/fstab fragments
UUID=abc123  /tmp   ext4  defaults          0  2
UUID=def456  /home  ext4  defaults          0  2
```

SECURE replacement:

```text
# Secure /etc/fstab fragments (UUIDs are illustrative)
UUID=abc123  /tmp   ext4  defaults,noexec,nosuid,nodev  0  2
UUID=def456  /home  ext4  defaults,nosuid,nodev         0  2
UUID=ghi789  /boot  ext4  defaults,ro                    0  2
```

What changed and why:

- `noexec` prevents running executables from `/tmp`, blocking a common staging technique for malware dropped into a writable temporary directory.
- `nosuid` ignores setuid and setgid bits, preventing privilege escalation via a crafted binary on that mount.
- `nodev` prevents character and block devices from being interpreted, blocking device-file attacks.
- `/boot` mounted `ro` stops ransomware or rootkits from modifying boot files even if the root account is compromised.

Required privileges: root. Apply with `sudo mount -o remount /tmp` for a safe live test, then confirm the fstab entry survives reboot. Verify with `findmnt -o TARGET,OPTIONS /tmp` and `mount | grep ' /tmp '`. Common error: applying `noexec` to a mount that legitimately needs executables, breaking applications. Test in a lab first. [[File-System-Security]] expands on these options.

## 6. Sudoers configuration

Although covered fully in [[User-and-Group-Configuration]], sudoers belongs in any Linux configuration map because it controls privilege escalation.

INSECURE example:

```text
# Insecure: password-free broad access
labuser ALL=(ALL) NOPASSWD: ALL
```

SECURE replacement:

```text
# Secure: named administrator with password and limited commands
Cmnd_Alias LAB_CMDS = /usr/bin/systemctl restart nginx, /usr/bin/apt update
Defaults   env_reset
Defaults   secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
Defaults   logfile="/var/log/sudo.log"
Defaults   !visiblepw
%sudo      ALL=(ALL:ALL) ALL
labuser    ALL=(root) LAB_CMDS
```

What changed and why:

- Removing blanket `NOPASSWD: ALL` restores a password prompt and an accountability record.
- `env_reset` and `secure_path` clean the environment and constrain the `PATH` used for commands, preventing PATH hijacking.
- `logfile` records sudo usage; `!visiblepw` stops sudo echoing the password.
- `Cmnd_Alias` limits the exact commands `labuser` may run with elevated rights.

Apply only with `visudo`, which checks syntax before saving. Verify with `sudo -l -U labuser` and `visudo -c`. Common error: a syntax mistake in sudoers can block all escalation, so always keep a root session open.

## Verification checklist

After any Linux configuration change, run a focused check:

```bash
sudo visudo -c                              # sudoers syntax
sudo sshd -t                                # SSH syntax (see SSH note)
sudo nginx -t                               # nginx syntax
sysctl net.ipv4.ip_forward                  # effective kernel value
findmnt -o TARGET,OPTIONS /tmp              # mount options
chage -l labuser                            # password ageing
```

## Summary

Linux security configuration centres on a handful of text files. `login.defs` sets account defaults; PAM stacks enforce authentication, password quality, and session rules; `limits.conf` bounds resources; sysctl files tune the kernel; fstab mount options restrict what a filesystem can do; and sudoers controls escalation. Each has a check command, and effective values matter more than file contents because later files and systemd units can override earlier settings.

## References

- [Linux man-pages: login.defs(5)](https://man7.org/linux/man-pages/man5/login.defs.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Linux man-pages: pam(7), pam.conf(5)](https://man7.org/linux/man-pages/man5/pam.conf.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Linux man-pages: limits.conf(5)](https://man7.org/linux/man-pages/man5/limits.conf.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Linux kernel documentation — sysctl](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/) — Linux Kernel Organization, current. Accessed 2026-11-23.
- [Linux man-pages: fstab(5)](https://man7.org/linux/man-pages/man5/fstab.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Ubuntu Server Documentation — Security](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
