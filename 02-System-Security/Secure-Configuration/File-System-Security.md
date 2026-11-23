---
title: File System Security
aliases:
  - Filesystem Security Configuration
  - Mount Options and ACLs
tags:
  - system-security
  - secure-configuration
  - filesystem
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# File System Security

> [!info]+ Key idea
>
> Filesystem security combines discretionary permissions, mount options, access control lists, and mandatory access control. Mount options restrict whole filesystems, ACLs refine per-user access, and SELinux or AppArmor confine processes beyond what file modes can express. On Windows, NTFS ACLs provide the equivalent fine-grained control.

## Version assumptions

Assume Ubuntu 24.04 LTS with a 6.x kernel and ext4, or Rocky Linux 9 with SELinux, or Windows Server 2022 with NTFS. Mount option names are stable but mandatory-access-control tools differ: Ubuntu uses AppArmor, RHEL-family systems use SELinux. Check with `uname -r`, `findmnt`, `getenforce` (SELinux), or `aa-status` (AppArmor).

> [!warning]+ Options differ by version
>
> Some filesystems do not honour all options. For example, `noexec` on a FAT or NTFS mount may behave differently, and overlay filesystems in containers have their own rules. Confirm the effective options with `findmnt` rather than trusting `/etc/fstab` alone.

## Layers of filesystem control

Four layers stack to protect files.

1. File modes and ownership: the classic owner/group/other read, write, execute bits.
2. Mount options: filesystem-wide restrictions such as `noexec`, `nosuid`, and `nodev`.
3. Access control lists (ACLs): per-user and per-group rules beyond the three class bits.
4. Mandatory access control (MAC): kernel-enforced policy such as SELinux or AppArmor that even root cannot casually ignore.

The diagram shows how a file access request passes through these layers.

```mermaid
flowchart TD
    P["Process requests file access"] --> M["Check file mode and ownership"]
    M --> O{"Mount options allow operation?"}
    O -->|No| D["Denied by kernel"]
    O -->|Yes| ACL{"ACL permits this user?"}
    ACL -->|No| D
    ACL -->|Yes| MAC{"SELinux or AppArmor permits?"}
    MAC -->|No| D
    MAC -->|Yes| OK["Access granted and audited"]
```

The key point is that access must pass every layer. A permissive mode bit does not help if the mount is `noexec` or the MAC policy denies the operation. This is defense in depth applied to files.

## 1. File modes and ownership

Linux modes use three classes (owner, group, other) and three permissions (read, write, execute). A secure baseline removes unnecessary world access.

INSECURE example:

```bash
# Insecure: world-readable private file and world-writable directory
chmod 644 /home/labuser/notes.txt
chmod 777 /srv/labshare
```

SECURE replacement:

```bash
# Secure: owner only for private file, group-writable share without world access
chmod 600 /home/labuser/notes.txt
chmod 770 /srv/labshare
chown root:labgroup /srv/labshare
```

What changed and why:

- `600` gives read and write only to the owner, protecting secrets in the file.
- `770` removes world access from the share while keeping group collaboration. `777` lets any local user modify or plant files.
- `chown` sets a deliberate owner and group instead of leaving defaults.

Verify with `stat -c '%a %U %G %n' ...` and `getfacl ...`. Common error: setting `777` to "fix" a permission problem, which removes all protection.

## 2. Mount options

Mount options restrict what operations are allowed on an entire filesystem. They are among the most useful hardening controls because they apply regardless of file modes.

| Option | Effect | Typical target |
|---|---|---|
| `noexec` | Prevents executing binaries from the mount | `/tmp`, writable data mounts |
| `nosuid` | Ignores setuid and setgid bits | `/tmp`, `/home`, removable media |
| `nodev` | Disables device special files on the mount | `/tmp`, `/home` |
| `ro` | Mounts read-only | `/boot` |
| `relatime` | Updates access times less often than `atime` | General filesystems |

INSECURE example in `/etc/fstab`:

```text
# Insecure fstab fragment
UUID=abc123  /tmp    ext4  defaults       0  2
UUID=ghi789  /boot   ext4  defaults       0  2
```

SECURE replacement:

```text
# Secure fstab fragment (UUIDs illustrative)
UUID=abc123  /tmp    ext4  defaults,noexec,nosuid,nodev   0  2
UUID=def456  /home   ext4  defaults,nosuid,nodev          0  2
UUID=ghi789  /boot   ext4  defaults,ro                     0  2
```

What changed and why:

- `noexec` on `/tmp` blocks the common pattern of dropping a binary in a world-writable directory and executing it.
- `nosuid` prevents a setuid root binary placed on a writable mount from granting privileges.
- `nodev` prevents creation and use of device files that could bypass normal access controls.
- `/boot` as read-only protects the kernel and bootloader configuration from modification by malware.

Apply safely with a remount test before reboot:

```bash
sudo mount -o remount,noexec,nosuid,nodev /tmp
findmnt -o TARGET,OPTIONS /tmp
```

Expected result: `findmnt` lists the three options. Common errors: breaking installers that run from `/tmp`, or discovering that a later systemd mount unit overrides the fstab entry. [[Linux-Security-Configuration]] contains a fuller fstab example.

> [!warning]+ Test noexec carefully
>
> Some applications legitimately execute helper binaries from `/tmp` or `/var/tmp`. Test in a lab and consider a separate mount for those applications instead of disabling the option globally.

## 3. Access control lists

An ACL extends the owner/group/other model with named users and groups. `setfacl` sets an entry and `getfacl` reads it.

INSECURE example, granting access by loosening the group class:

```bash
# Insecure: give everyone write access
chmod 666 /srv/labshare/report.txt
```

SECURE replacement with an ACL:

```bash
# Secure: grant write to one named user only
setfacl -m u:labuser:rw /srv/labshare/report.txt
getfacl /srv/labshare/report.txt
```

What changed and why:

- `666` gives every local user write access to the file.
- The ACL grants write to `labuser` specifically, leaving other users unaffected. The `+` in `ls -l` output indicates an ACL is present.
- `getfacl` shows the named entry and the mask, which caps the effective permissions.

Required privileges: the file owner or root. Common error: forgetting that the ACL mask can reduce effective permissions; use `setfacl -m m::rwx` when entries appear ineffective.

## 4. Mandatory access control

MAC adds kernel-enforced labels or profiles that confine processes. Unlike discretionary permissions, a MAC decision cannot be overridden by an ordinary user, and often not even by root without an explicit policy change.

SELinux (Security-Enhanced Linux) assigns a context (a label) to every process and object and enforces policy rules about which contexts may interact. Rocky Linux 9 uses SELinux by default. Commands include `getenforce`, `sestatus`, `ls -Z`, and `ausearch`.

AppArmor (Application Armor) uses per-program profiles that list allowed paths and capabilities. Ubuntu uses AppArmor by default. Commands include `aa-status`, `aa-genprof`, and profiles in `/etc/apparmor.d/`.

INSECURE example, a service running with an unconfined or overly permissive profile:

```bash
# Insecure: print context and see an unconfined process
ps -eZ | grep nginx
# Example output (illustrative): unconfined_u:unconfined_r:unconfined_t nginx
```

SECURE replacement for an SELinux host:

```bash
# Secure: ensure enforcing mode and correct file context
sudo setenforce 1
sudo semanage fcontext -a -t httpd_sys_content_t '/srv/www(/.*)?'
sudo restorecon -Rv /srv/www
getenforce
```

What changed and why:

- `setenforce 1` turns SELinux from permissive (log only) into enforcing (log and deny).
- `semanage fcontext` assigns the web content type to a directory tree, and `restorecon` applies it.
- `getenforce` should return `Enforcing`.

Common error: changing file modes to fix a problem that is actually a label problem. On SELinux hosts, check `/var/log/audit/audit.log` with `ausearch -m AVC` before loosening permissions.

> [!note+] Containers and MAC
>
> Container runtimes rely on SELinux or AppArmor to separate containers from the host. Disabling MAC to make a container work removes a major boundary. See `Environment-Variable-Security` and `Secrets-Management` for related container concerns.

## 5. Windows NTFS ACLs

Windows files and folders carry discretionary access control lists (DACLs) made of access control entries (ACEs), each granting or denying rights to a security principal (user or group). PowerShell exposes them through `Get-Acl` and `Set-Acl`.

INSECURE example, granting full control to everyone:

```powershell
# Insecure: broad access to a data folder
icacls C:\LabData /grant Everyone:(F)
```

SECURE replacement:

```powershell
# Secure: grant modify to a specific lab group, remove Everyone
icacls C:\LabData /grant 'LabGroup:(OI)(CI)M'
icacls C:\LabData /remove Everyone
icacls C:\LabData
```

What changed and why:

- `(F)` grants full control, including changing permissions. `Everyone` includes all users, so any compromised account can alter the data.
- `LabGroup:(OI)(CI)M` grants modify rights to one group, with object inherit and container inherit so subfolders and files inherit the rule.
- Removing the `Everyone` entry closes the broad grant.
- The final `icacls` command prints the resulting ACL for verification.

Required privileges: owner or administrator. Expected result: only the intended principals appear with the intended rights. Common error: removing inherited permissions without understanding them, which can deny access to needed system groups.

> [!note+] NTFS versus share permissions
>
> When a folder is shared over the network, the effective access is the intersection of the share permission and the NTFS ACL. A share set to Everyone/Full is still limited by a restrictive NTFS ACL, but the reverse is also true.

## Verification checklist

```bash
# Linux
findmnt -o TARGET,OPTIONS /tmp /home /boot
stat -c '%a %U %G %n' /home/labuser/notes.txt
getfacl /srv/labshare/report.txt
getenforce            # SELinux
sudo aa-status        # AppArmor
```

```powershell
# Windows
icacls C:\LabData
Get-Acl C:\LabData | Format-List
```

## Summary

Filesystem security stacks file modes, mount options, ACLs, and mandatory access control. Mount options such as `noexec`, `nosuid`, and `nodev` apply to whole filesystems and are verified with `findmnt`; ACLs refine access for named users; SELinux and AppArmor add kernel-enforced confinement that file modes cannot provide. Windows uses NTFS ACLs managed with `icacls` or `Get-Acl`/`Set-Acl`. Always check effective values and test restrictive options in a lab before deployment.

## References

- [Linux man-pages: mount(8) and fstab(5)](https://man7.org/linux/man-pages/man8/mount.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Linux man-pages: acl(5), setfacl(1)](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Red Hat Documentation — Using SELinux](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/index) — Red Hat, RHEL 9, current. Accessed 2026-11-23.
- [AppArmor Documentation](https://gitlab.com/apparmor/apparmor/-/wikis/Documentation) — AppArmor project, current. Accessed 2026-11-23.
- [Microsoft Learn — icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — Access Control in Windows](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control) — Microsoft, current. Accessed 2026-11-23.
