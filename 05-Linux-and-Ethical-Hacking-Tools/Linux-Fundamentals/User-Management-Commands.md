---
title: User Management Commands
aliases:
  - useradd command
  - usermod command
  - userdel command
  - groupadd command
  - passwd command
  - chage command
  - su command
  - sudo command
tags:
  - linux
  - command-reference
  - users
  - administration
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# User Management Commands

> [!info]+ Key idea
>
> User management commands create, change, and remove accounts and groups, set passwords and ageing rules, and switch between identities. They directly edit the account databases and login files, so mistakes can lock users out or grant unintended privileges.

Linux stores local account information in a few plain-text databases. `/etc/passwd` holds one line per account with the username, UID, primary GID, home directory, and login shell. `/etc/shadow` holds password hashes and ageing fields and is readable only by root. `/etc/group` defines groups and their members. Commands such as `useradd` and `groupadd` edit these files through a consistent interface, which is safer than editing them by hand.

A UID (user identifier) is the number the kernel uses for a user; a GID (group identifier) is the equivalent for a group. On Debian-based systems the first regular user usually has UID 1000, while Red Hat-based systems often start at 1000 as well. UID 0 is the root account. A system account typically has a UID below 1000 and no valid login shell.

```mermaid
flowchart TD
    A["Create account"] --> B["useradd or adduser"]
    B --> C["Set password with passwd"]
    C --> D["Adjust with usermod and chage"]
    D --> E["Add to groups with gpasswd or usermod"]
    E --> F["Switch identity with su or sudo"]
    F --> G["Remove with userdel when done"]
```

The diagram shows the lifecycle of an account in a lab. Follow it in order and verify each step before moving on.

> [!warning]+ Authorized use only
>
> Perform every account change in a personal VM or a lab system you control. Snapshot the VM before changing privileges. Never create accounts on, or change accounts on, systems you do not own or administer. Use dummy credentials such as `test`/`dummy` and delete test accounts when the exercise ends.

---

## useradd

Purpose. `useradd` creates a new user account and updates `/etc/passwd`, `/etc/shadow`, `/etc/group`, and the home directory. It is a low-level utility: by default it does not set a password or create a home directory unless told to, which makes it predictable for scripts but easy to misuse interactively. The friendlier `adduser` wrapper is described below.

Syntax.

```text
useradd [OPTION]... LOGIN
```

Important options.

- `-u UID`: assign a specific user identifier. Must be unique unless `-o` is used.
- `-g GROUP`: set the primary group by name or GID. Without this, a group with the same name as the user is created on many systems, depending on site configuration.
- `-G GROUPS`: add the user to supplementary groups, given as a comma-separated list.
- `-d HOME`: set the home directory path.
- `-m`: create the home directory if it does not exist. Its contents are copied from `/etc/skel`.
- `-k SKEL`: use an alternative skeleton directory instead of `/etc/skel`.
- `-s SHELL`: set the login shell, for example `/bin/bash`. Use `/usr/sbin/nologin` for a service account that must not log in.
- `-c COMMENT`: set the GECOS field, a descriptive comment often holding the user's full name.
- `-e EXPIRE_DATE`: set an account expiry date in `YYYY-MM-DD` form.
- `-f DAYS`: set the number of days after password expiry before the account is disabled.
- `-r`: create a system account, with a UID from the system range and no home directory by default.
- `-M`: do not create the home directory even if site defaults say to.
- `-o`: allow a non-unique UID, which creates a user equivalent to another account. This is dangerous and rarely appropriate.
- `-p PASSWORD`: set an encrypted password string. Never pass a plain-text password here; prefer `passwd`.
- `-D`: print or set the defaults used by useradd, which come from `/etc/default/useradd` on Debian systems.

Arguments. A single login name, which must be unique and should follow the system's naming rules.

Privileges. Root or equivalent privileges are required. Typically run with `sudo`.

Expected output (illustrative). `useradd` is silent on success. A failure looks like:

```text
useradd: user 'student2' already exists
```

Verification is done by inspecting the account, not by reading output.

Practical examples.

```bash
sudo useradd -m -s /bin/bash -c 'Lab Student' student2
sudo useradd -m -G sudo -s /bin/bash auditor
sudo useradd -r -s /usr/sbin/nologin labsvc
sudo useradd -u 1500 -m -d /home/testuser testuser
sudo passwd student2
```

Always set a password with `passwd` immediately after creating an account, because a new account is usually locked until a password is set. Use a dummy password in a lab and record it securely.

Common errors.

- `useradd: user 'x' already exists`: the login is taken. Choose another name or modify the existing account.
- `useradd: group 'x' exists - if you want to add this user to that group, use -g`: the default user-private group conflicts with an existing group.
- New user cannot log in: no password was set, or the shell does not exist. Check with `passwd -S user` and `getent passwd user`.
- Home directory missing: `-m` was omitted. Create it with `mkhomedir_helper` where available, or use `usermod -m -d`.
- `useradd: invalid user name`: the name contains illegal characters or is too long. Use letters, digits, hyphens, and underscores.

Security implications. Account creation is a privileged operation with direct security consequences. Assigning UID 0 to a second account creates another root equivalent; using `-o` invites this mistake. Adding a user to `sudo`, `wheel`, `docker`, or `lxd` grants powerful access and should be deliberate. A service account with a valid login shell expands the attack surface, so use `/usr/sbin/nologin` or `/bin/false` for accounts that run daemons. Account names and existence are information that attackers enumerate, so avoid descriptive names that reveal roles. Audit new accounts regularly and remove test accounts after labs.

Verification. Confirm with `id user`, `getent passwd user`, and `ls -ld /home/user`. Check group membership with `groups user` and the account status with `passwd -S user`. Review the relevant lines in `/etc/passwd`, `/etc/shadow`, and `/etc/group` with `getent` rather than direct reads where possible.

Related commands. `adduser` is a friendlier interactive wrapper. `usermod` changes an existing account. `userdel` removes one. `passwd` sets the password. `chage` controls ageing. `groupadd` creates groups. `getent` queries account databases.

Implementation differences. GNU/Linux `useradd` from the `shadow` package supports all the options listed. BusyBox `useradd` supports a smaller set, often `-u`, `-g`, `-G`, `-d`, `-s`, `-c`, `-r`, `-h` for home directory, and `-D` is often absent. BSD systems use `pw user add` or `adduser` rather than `useradd`, with different option names. The default behaviour for user-private groups depends on distribution configuration, so always check the result.

---

## adduser

Purpose. `adduser` is a higher-level, interactive wrapper around `useradd` on Debian-based systems. It prompts for a password and user details, creates the home directory, and applies sensible defaults. It exists to make account creation less error-prone for humans, while `useradd` remains the predictable choice for scripts.

Syntax.

```text
adduser [OPTION]... USER [GROUP]
```

Important options.

- `--home DIR`: use a specific home directory.
- `--shell SHELL`: use a specific login shell.
- `--uid UID`: assign a specific UID.
- `--gid GID`: assign a specific primary GID.
- `--group GROUP`: add to an existing group instead of creating a user-private group.
- `--ingroup GROUP`: similar, with slightly different group-handling behaviour depending on version.
- `--no-create-home`: skip home directory creation.
- `--disabled-login`: create the account without setting a password, so it cannot log in with one.
- `--disabled-password`: create the account with no password prompt but allow other authentication methods.
- `--gecos GECOS`: set the comment field non-interactively.
- `--system`: create a system account.
- `--quiet` / `-q`: reduce output.
- `--help`, `--version`: display help or version.

Arguments. A username and an optional group.

Privileges. Root or `sudo` is required.

Expected output (illustrative). An interactive run prompts for a password and details:

```text
Adding user 'student3' ...
Adding new group 'student3' (1003) ...
Adding new user 'student3' (1003) with group 'student3' ...
Creating home directory '/home/student3' ...
Enter new UNIX password:
```

Prompts and wording vary by version.

Practical examples.

```bash
sudo adduser student3
sudo adduser --disabled-login labsvc2
sudo adduser --shell /bin/sh --no-create-home testacct
```

Common errors.

- `adduser: command not found`: on Red Hat-based systems, `adduser` is a symlink to `useradd` with different behaviour; use `useradd` there or install the package that provides the Debian wrapper.
- Prompting when you expected a non-interactive command: provide the required options or use `useradd` in scripts.
- Password not applied with `--disabled-login`: that is the intended behaviour; set a password later with `passwd` if needed.

Security implications. Because `adduser` prompts for a password, it avoids the common mistake of creating an account with no password. However, interactive prompts can lead to weak or reused passwords. Use it for human-created lab accounts, and use `useradd` with explicit options for automation. Apply the same caution about privileged groups as with `useradd`.

Verification. Use `id`, `getent passwd`, and `passwd -S` to confirm the account and its password status. Check that the home directory exists with the right ownership using `ls -ld`.

Related commands. `useradd` is the lower-level alternative. `deluser` is the Debian wrapper for removal. `usermod`, `passwd`, and `chage` for follow-up changes.

Implementation differences. The interactive Debian `adduser` is a Perl script with the options shown. On Red Hat and related distributions, `adduser` is simply a link to `useradd` and does not prompt. BSD systems use `adduser` in a different form. Check `adduser --help` before relying on wrapper-specific options.

---

## usermod

Purpose. `usermod` changes the properties of an existing account: its name, UID, home directory, shell, comment, group memberships, expiry, and login status. It edits the same databases as `useradd` and is the standard tool for account changes.

Syntax.

```text
usermod [OPTION]... LOGIN
```

Important options.

- `-l NEWNAME`: change the login name. The home directory and mail spool are not renamed automatically.
- `-u UID`: change the UID. Files owned by the old UID are not changed automatically.
- `-g GROUP`: change the primary group.
- `-G GROUPS`: set the supplementary groups. This replaces the existing list, so include all desired groups. Add `-a` to append instead.
- `-a` / `--append`: with `-G`, add to the current supplementary groups instead of replacing them. Forgetting `-a` is a classic mistake.
- `-d HOME`: change the home directory. Add `-m` to move the contents to the new location.
- `-m` / `--move-home`: move the home directory contents. Must be combined with `-d`.
- `-s SHELL`: change the login shell.
- `-c COMMENT`: change the comment field.
- `-e EXPIRE_DATE`: set an expiry date.
- `-f DAYS`: set the inactive period after password expiry.
- `-L` / `--lock`: lock the account by prefixing the password hash with an exclamation mark.
- `-U` / `--unlock`: remove the lock.
- `-o`: allow a non-unique UID.
- `-p PASSWORD`: set an encrypted password string; prefer `passwd`.

Arguments. The login name to modify.

Privileges. Root or `sudo` is required.

Expected output (illustrative). `usermod` is silent on success. An error looks like:

```text
usermod: user 'student2' does not exist
```

Practical examples.

```bash
sudo usermod -aG sudo student2
sudo usermod -s /usr/sbin/nologin labsvc
sudo usermod -c 'Lab Student Two' student2
sudo usermod -d /home/newdir -m student2
sudo usermod -L student2
sudo usermod -e 2026-12-31 student2
```

The first example is the correct way to grant sudo access while preserving existing group memberships. Never omit `-a` when you intend to append.

Common errors.

- Removing group memberships by using `-G` without `-a`: this is one of the most damaging account-management mistakes. Check with `groups user` before and after.
- `usermod: user is currently used by process N`: you tried to change a UID or name while the user is logged in. Log the user out first.
- Home directory not moved: `-m` was omitted with `-d`.
- Locked account still accessible via SSH keys: `-L` affects password authentication; keys may still work. Check SSH configuration as well.
- Changing a UID without fixing file ownership: files still belong to the old numeric UID. Use `chown -R` on lab data if this is intentional.

Security implications. `usermod -aG` on administrative groups is a privilege grant and must be treated as such. Locking accounts with `-L` is a response action when an account is suspected compromised, but remember that existing sessions and SSH keys may remain valid; combine it with session termination and key review. Changing a login name or UID can break file ownership, scheduled jobs, and service configurations. Account changes should be logged and reviewed, since attackers create or modify accounts to establish persistence.

Verification. Confirm with `id`, `groups`, `getent passwd`, and `passwd -S`. After a group change, start a new login session and test access to a resource that requires the group. After locking, attempt a new login in a lab and confirm it fails.

Related commands. `useradd`, `userdel`, `groupadd`, `gpasswd`, `passwd`, `chage`, and `getent`. `chown` fixes file ownership after a UID change.

Implementation differences. GNU/Linux `usermod` supports all listed options. BusyBox `usermod` supports a reduced set, often `-u`, `-g`, `-G`, `-d`, `-s`, `-c`, `-l`, `-L`, and `-U`. BSD systems use `pw usermod` with different option names. The `-a` requirement with `-G` is GNU-specific in its exact form; always verify group membership afterwards.

---

## userdel

Purpose. `userdel` removes a user account and its related entries from the account databases. It can also remove the home directory and mail spool, which is destructive and must be deliberate. Removing an account does not automatically fix files left behind that are owned by the old UID.

Syntax.

```text
userdel [OPTION]... LOGIN
```

Important options.

- `-r` / `--remove`: remove the home directory and mail spool along with the account. This deletes data permanently.
- `-f` / `--force`: remove the account even if the user is still logged in, and force removal of the home directory with `-r`. Also removes the group if it has no other members on some systems.
- `-Z` / `--selinux-user`: remove the SELinux user mapping for the account.

Arguments. The login name to remove.

Privileges. Root or `sudo` is required.

Expected output (illustrative). `userdel` is silent on success. Failures look like:

```text
userdel: user 'student2' is currently used by process 2411
```

Practical examples.

```bash
sudo userdel testacct
sudo userdel -r labstudent
sudo userdel -f -r oldtest
```

Prefer removal without `-r` until you have confirmed the home directory contains nothing you need, then remove it separately after a backup.

Common errors.

- `userdel: user is currently used by process`: terminate the user's sessions first, for example with `pkill -u user` in a lab after verifying it is safe.
- Files remain owned by the deleted UID: `userdel` does not search the filesystem. Use `find / -uid OLDUID -print` in a lab and decide what to do, or use `chown` to reassign.
- Home directory not removed: `-r` was omitted.
- Deleting a system account by mistake: check `id` and `/etc/passwd` before removal. Snapshot the VM.

Security implications. Account removal is part of offboarding and incident response, but deleting an account can destroy evidence. In an investigation, lock the account and preserve its files first rather than deleting immediately. Attackers may delete accounts to cover their tracks, so unexpected account deletion is a detection signal. Files owned by a removed UID become orphaned and may still be readable through group or world permissions. Removing a user's home directory may delete SSH keys and shell history that are valuable evidence.

Verification. Confirm the account is gone with `id user` (which should fail) and `getent passwd user`. Check the home directory with `ls -ld /home/user`. Search for orphaned files with `find / -uid OLDUID -print 2>/dev/null` in a lab. Review `/etc/passwd`, `/etc/shadow`, and `/etc/group` entries.

Related commands. `deluser` is the Debian wrapper. `useradd`, `usermod`, `groupdel`, `passwd -l`, and `chage` for related operations. `find` and `chown` for orphaned files.

Implementation differences. GNU/Linux `userdel` supports `-r`, `-f`, and `-Z`. BusyBox `userdel` supports `-r` in many builds but not `-f` or `-Z`. BSD uses `pw userdel` with different option names. The behaviour of removing an associated user-private group differs by distribution and configuration.

---

## groupadd, groupmod, and groupdel

Purpose. These three commands manage groups. A group is a named collection of users used for access control; its GID is the number the kernel uses. `groupadd` creates a group, `groupmod` changes a group's name or GID, and `groupdel` removes one.

Syntax.

```text
groupadd [OPTION]... GROUP
groupmod [OPTION]... GROUP
groupdel [OPTION]... GROUP
```

Important options for groupadd.

- `-g GID`: assign a specific group identifier.
- `-r`: create a system group with a GID from the system range.
- `-f` / `--force`: exit successfully if the group already exists.
- `-o`: allow a non-unique GID.
- `-K KEY=VALUE`: override configuration values from `/etc/login.defs`.

Important options for groupmod.

- `-g GID`: change the GID. Files owned by the old GID are not updated automatically.
- `-n NEWNAME`: rename the group.
- `-o`: allow a non-unique GID.

Important options for groupdel.

- `-f` / `--force`: force removal even if the group is the primary group of a user, on systems that support it. This is dangerous.
- `-R DIR` (some systems): operate in a chroot directory.

Arguments. A group name for each command.

Privileges. Root or `sudo` is required for all three.

Expected output (illustrative). All three are silent on success. Errors look like:

```text
groupadd: group 'labteam' already exists
groupdel: cannot remove the primary group of user 'student2'
```

Practical examples.

```bash
sudo groupadd labteam
sudo groupadd -g 1500 analysts
sudo groupmod -n labusers labteam
sudo groupmod -g 1600 analysts
sudo useradd -m -G labusers -s /bin/bash labuser
sudo groupdel labteam
```

Common errors.

- Removing a primary group that is still in use: `groupdel` refuses. Change the users' primary group first with `usermod -g`.
- `groupmod: GID already in use`: choose a unique GID or use `-o` only if you understand the consequences.
- Group membership changes not visible in existing sessions: log out and back in, or use `newgrp`.
- Confusing `usermod -G` with group management: adding a user to a group is a user change, done with `usermod -aG` or `gpasswd`.

Security implications. Groups are a core access-control mechanism. Creating a group with a broad membership and then granting it access to sensitive files can accidentally expose data. Privileged groups such as `sudo`, `wheel`, `adm`, and `docker` deserve special scrutiny. Renaming or changing a group's GID can break file ownership and scheduled tasks. Attackers sometimes create groups or add themselves to existing ones to persist access, so monitor group changes.

Verification. Confirm with `getent group NAME`, `id user`, and `groups user`. Check GID uniqueness with `getent group`. After a rename, verify file ownership with `ls -n` to see numeric IDs.

Related commands. `gpasswd` manages group passwords and membership. `usermod -aG` adds a user to a group. `newgrp` switches the primary group in a session. `getent` queries the group database. `/etc/group` is the underlying file.

Implementation differences. GNU/Linux `groupadd`, `groupmod`, and `groupdel` come from the shadow package. BusyBox provides reduced versions in many builds. BSD systems use `pw groupadd`, `pw groupmod`, and `pw groupdel`. The `-f` and `-R` options vary. Use `getent group` to verify results regardless of implementation.

---

## passwd

Purpose. `passwd` sets or changes a user's password and controls password status. It updates the hashed password in `/etc/shadow` and applies the ageing rules configured there. It also has administrative modes for locking accounts, forcing expiry, and querying status.

Syntax.

```text
passwd [OPTION]... [USER]
```

Important options.

- No arguments: change the current user's password, prompting for the old one first.
- `USER` as argument: root can change another user's password without knowing the old one.
- `-l` / `--lock`: lock an account by disabling password authentication.
- `-u` / `--unlock`: unlock an account.
- `-d` / `--delete`: remove the password, leaving the account with no password. This is dangerous and rarely appropriate.
- `-e` / `--expire`: force the password to expire, requiring a change at next login.
- `-S` / `--status`: show account status, including whether a password is set, locked, or expired.
- `-i DAYS` / `--inactive DAYS`: set the inactive period after expiry.
- `-n DAYS` / `--minimum DAYS`: set the minimum days between password changes.
- `-x DAYS` / `--maximum DAYS`: set the maximum days a password is valid.
- `-w DAYS` / `--warning DAYS`: set the warning days before expiry.
- `--stdin`: read the new password from standard input. Use with extreme care because the password may appear in process listings or shell history.

Arguments. An optional username.

Privileges. Changing your own password requires knowing the old one. Changing another user's password requires root. Viewing status with `-S` is generally allowed.

Expected output (illustrative). A status query prints a compact line:

```text
student2 P 11/25/2026 0 99999 7 -1
```

The fields are the account name, status flag (`P` for usable password, `L` for locked, `NP` for no password), last change date, minimum age, maximum age, warning period, and inactive period.

Practical examples.

```bash
passwd
sudo passwd student2
passwd -S student2
sudo passwd -l student2
sudo passwd -u student2
sudo passwd -e student2
```

In labs use a dummy password such as `LabTemp123!` and record it in your lab notes, never as a real credential.

Common errors.

- `passwd: Authentication token manipulation error`: often caused by a full filesystem, an unwritable `/etc/shadow`, or a mismatched entry between `/etc/passwd` and `/etc/shadow`.
- `passwd: You may not view or modify password information for user`: you need root for another user.
- `BAD PASSWORD: it is too short`: PAM (Pluggable Authentication Modules) enforces password policy. Choose a stronger lab password.
- Unlocking with `-u` failing because the account has no password: set a password first with `passwd user`.
- Password on the command line with `--stdin` leaking into logs: prefer interactive entry.

Security implications. Passwords are a primary authentication factor, so `passwd` is a security-critical command. Password policy is enforced through PAM and `/etc/login.defs`; weak passwords undermine the whole system. Locking accounts with `passwd -l` is a common containment step, but as with `usermod -L`, existing sessions and SSH keys may still work. Removing a password with `-d` allows passwordless login and should never be used on a real system. Never include real credentials in lab examples or reports.

Verification. Confirm the change with `passwd -S user` and by testing a login in the lab. Check the shadow entry's last-change field with `sudo getent shadow user` where permitted. After locking, verify a new password login fails.

Related commands. `chage` controls ageing in more detail. `usermod -L` and `-U` also lock accounts. `getent shadow` reads the shadow database. `pwck` checks account database consistency. `su` and `sudo` use the authentication system.

Implementation differences. GNU/Linux `passwd` from the shadow package supports all listed options. BusyBox `passwd` supports changing passwords and `-l`, `-u`, `-d` in many builds but not `-S`, `-e`, or the ageing options. BSD `passwd` has a different option set, often `-l`, `-u`, `-d`, `-e`, and `-S` with similar meanings but different output. Password policy behaviour is driven by PAM on Linux and by different mechanisms on BSD.

---

## chage

Purpose. `chage` (change age) views and sets password and account ageing rules stored in `/etc/shadow`. It controls when a password must be changed, when warnings begin, when an account becomes inactive, and when the account expires. It is a key tool for enforcing password rotation and for setting temporary accounts.

Syntax.

```text
chage [OPTION]... LOGIN
```

Important options.

- `-l` / `--list`: show the current ageing settings for the account.
- `-d LAST_DAY` / `--lastday LAST_DAY`: set the date of the last password change, either as `YYYY-MM-DD` or days since 1 January 1970.
- `-m MIN_DAYS` / `--mindays`: minimum days between password changes. Zero allows immediate changes.
- `-M MAX_DAYS` / `--maxdays`: maximum days a password remains valid.
- `-W WARN_DAYS` / `--warndays`: days before expiry when the user is warned.
- `-I INACTIVE` / `--inactive`: days after expiry before the account is disabled.
- `-E EXPIRE_DATE` / `--expiredate`: account expiry date, or `-1` for never.
- `--dateprec` and related formatting options exist in newer versions; check local help.

Arguments. A login name. With `-l`, the settings are printed.

Privileges. Root is required to change settings; listing with `-l` is generally allowed.

Expected output (illustrative). A listing looks like:

```text
Last password change                                    : Nov 25, 2026
Password expires                                        : Feb 23, 2027
Password inactive                                       : never
Account expires                                         : never
Minimum number of days between password change          : 0
Maximum number of days between password change          : 90
Number of days of warning before password expires       : 7
```

Practical examples.

```bash
chage -l student2
sudo chage -M 90 -m 7 -W 14 student2
sudo chage -E 2026-12-31 tempuser
sudo chage -d 0 student2
sudo chage -E -1 student2
```

The `-d 0` trick sets the last-change date to the epoch, which forces a password change at next login. It is commonly used after creating an account with a temporary password.

Common errors.

- `chage: user 'x' does not exist`: the account is not local or is misspelled.
- `chage: invalid date`: use `YYYY-MM-DD` or a numeric day count.
- Settings appear not to apply: verify with `chage -l` and check that PAM modules such as `pam_unix` are in use.
- Confusing account expiry with password expiry: `-E` disables the account; `-M` expires the password. They are different fields.

Security implications. Password ageing reduces the window of opportunity for a stolen password but can encourage weak passwords or written-down credentials if intervals are too aggressive. Account expiry with `-E` is useful for temporary contractors and lab accounts, ensuring access ends automatically. As with `passwd`, ageing settings do not terminate existing sessions or invalidate SSH keys. Attackers may inspect ageing settings to understand account policy, but changing them requires root.

Verification. Always confirm with `chage -l user` after changes. Cross-check with `passwd -S` and with `sudo getent shadow user` where permitted. Test expiry behaviour only in a lab with a test account.

Related commands. `passwd` for password changes and status. `usermod -e` for account expiry. `getent shadow` for raw data. `login.defs` for system defaults. `faketime` can be used in labs to test ageing without waiting.

Implementation differences. GNU/Linux `chage` comes from the shadow package and supports the options listed. BusyBox `chage` exists in some builds with `-l`, `-d`, `-E`, `-I`, `-m`, `-M`, and `-W`. BSD systems do not use chage; they use `pw usermod` with expiry options or `passwd -e`. Date handling and output formatting differ, so use `YYYY-MM-DD` for portability.

---

## gpasswd

Purpose. `gpasswd` administers `/etc/group` and `/etc/gshadow`, managing group membership, group administrators, and group passwords. It is the group counterpart to `passwd` and is the cleanest way to add or remove a member of a group without replacing the whole membership list.

Syntax.

```text
gpasswd [OPTION] GROUP
```

Important options.

- `-a USER` / `--add USER`: add a user to the group.
- `-d USER` / `--delete USER`: remove a user from the group.
- `-A USER` / `--administrators USER`: set group administrators who can add and remove members.
- `-M USERS` / `--members USERS`: set the complete member list, replacing existing members.
- `-r` / `--remove-password`: remove the group password.
- `-R` / `--restrict`: restrict group membership to members listed in `/etc/gshadow`.
- `-h` / `--help`: show help.

Arguments. A group name, plus the option that selects the operation.

Privileges. Root is required for most operations. Members listed as group administrators can perform some operations with the group password, a legacy feature rarely used today.

Expected output (illustrative). `gpasswd` is usually silent on success. An error looks like:

```text
gpasswd: group 'labteam' does not exist
```

Practical examples.

```bash
sudo gpasswd -a student2 labteam
sudo gpasswd -d student2 labteam
sudo gpasswd -M alice,bob labteam
sudo gpasswd -A alice labteam
getent group labteam
```

The first example is an alternative to `usermod -aG labteam student2` and preserves other memberships automatically.

Common errors.

- `gpasswd: user 'x' is not a member of 'y'`: you tried to delete a member that is not present.
- Group changes not visible in an existing session: log out and back in, or use `newgrp`.
- `-M` replacing a list unintentionally: use `-a` for incremental additions.
- `gpasswd: group does not exist`: create it first with `groupadd`.

Security implications. Group membership controls access to shared files, devices, and privileged operations. Adding a user to `sudo`, `wheel`, or `docker` through gpasswd is a privilege escalation and should require the same approval as any administrative change. Group passwords are a weak, legacy mechanism and should not be used; modern systems rely on sudo and group membership instead. Monitor group changes as a persistence technique, since adding a user to a privileged group survives reboots.

Verification. Confirm with `getent group GROUP` and `id USER` or `groups USER`. Repeat in a new login session to ensure the change is effective. Check `/etc/gshadow` with root if you need to inspect administrators.

Related commands. `groupadd`, `groupmod`, `groupdel`, `usermod -aG`, `newgrp`, `getent`. `/etc/group` and `/etc/gshadow` are the underlying databases.

Implementation differences. GNU/Linux `gpasswd` from the shadow package supports the options shown. BusyBox may not include gpasswd. BSD systems use `pw groupmod -m` to manage membership instead. The group-password features are largely specific to the shadow implementation and are rarely used.

---

## su

Purpose. `su` (substitute user) starts a shell or runs a command as another user. When invoked as `su -`, it simulates a full login with that user's environment, home directory, and PATH. It is the traditional way to switch accounts from a terminal and is distinct from `sudo`, which runs a single command with policy control.

Syntax.

```text
su [OPTION]... [-] [USER [ARG]...]
```

Important options.

- `-` / `-l` / `--login`: provide a login-like environment for the target user, including HOME, SHELL, USER, and PATH, and change to the home directory. Strongly preferred for interactive switches.
- `-c COMMAND` / `--command=COMMAND`: run a single command as the target user instead of starting an interactive shell.
- `-s SHELL` / `--shell=SHELL`: use a specific shell.
- `-m` / `-p` / `--preserve-environment`: preserve most of the current environment instead of setting the target user's.
- `--session-command=COMMAND`: like `-c` but without creating a new session on some systems.
- `-f` / `--fast`: pass `-f` to the shell, useful for restricted shells.

Arguments. An optional username; root is assumed if omitted. Additional arguments are passed to the shell.

Privileges. You must know the target user's password, unless you are root. Switching to root requires the root password, which many modern distributions disable in favour of sudo.

Expected output (illustrative). After a successful `su - student2`, the prompt changes to reflect the new user and directory:

```text
student2@lab-vm:~$
```

A failure looks like:

```text
su: Authentication failure
```

Practical examples.

```bash
su - student2
su -c 'whoami' student2
sudo su -
su -s /bin/sh labsvc -c 'id'
```

The `sudo su -` form uses sudo's authorization then starts a root login shell; many administrators prefer `sudo -i` for clearer auditing.

Common errors.

- `su: Authentication failure`: the password is wrong, or the target account is locked. Check with `passwd -S` as root.
- Environment still pointing at the old user: you omitted `-`. Use `su - USER` for a clean environment.
- `su: must be run from a terminal`: some configurations require a TTY; use a real terminal rather than a script.
- Staying in the old shell after `exit` confusion: type `exit` or press `Ctrl+D` to return.
- Accounts with `/usr/sbin/nologin` cannot be switched to interactively; use `su -s /bin/bash user -c 'command'` only if authorized.

Security implications. `su` is a privilege-change mechanism and a focus of security attention. It prompts for the target account's password, which means sharing the root password defeats accountability; sudo is preferred because it authenticates the caller and logs each command. Successful and failed `su` attempts are recorded in authentication logs, which are valuable for detecting brute-force and privilege-escalation attempts. Attackers use `su` after obtaining credentials, so monitor for switches to privileged accounts. Avoid `su` in scripts; use sudo with explicit commands and logging.

Verification. Confirm the new identity with `whoami`, `id`, and `echo "$HOME"`. Check authentication logs with `journalctl -t su` or `/var/log/auth.log` to see the recorded attempt. After exiting, confirm you are back to the original user.

Related commands. `sudo` for policy-controlled command execution. `login` for a full login. `exit` to leave the shell. `su -c` for single commands. `runuser` for non-interactive switching without a password when root.

Implementation differences. GNU/Linux `su` from util-linux or shadow supports `-`, `-l`, `-c`, `-s`, `-m`, and `-f`. BSD `su` supports `-`, `-l`, `-c`, `-s`, and `-m` with similar meanings and may require membership in the `wheel` group to become root. BusyBox `su` supports `-`, `-l`, `-c`, `-s`, and `-m` in many builds. PAM configuration strongly affects behaviour on Linux.

---

## sudo

Purpose. `sudo` allows an authorized user to run a command as another user, usually root, according to rules in `/etc/sudoers`. It provides accountability by authenticating the caller and logging each command, which is why it is preferred over sharing the root password or using `su` for administrative work. It can also run commands as other non-root users.

Syntax.

```text
sudo [OPTION]... [COMMAND [ARG]...]
```

Important options.

- No arguments: list the current user's sudo privileges in a formatted form on many systems.
- `-u USER` / `--user=USER`: run the command as USER instead of root.
- `-i` / `--login`: run the target user's login shell with a login-like environment.
- `-s` / `--shell`: run a shell as the target user with a more minimal environment change.
- `-l` / `--list`: list allowed commands. `-lU USER` lists privileges for another user when run by root.
- `-v` / `--validate`: refresh the authentication timestamp without running a command, extending the grace period.
- `-k` / `--reset-timestamp`: invalidate the cached authentication so a password is required again.
- `-K` / `--remove-timestamp`: similar to `-k` but also removes the timestamp file on some systems.
- `-n` / `--non-interactive`: never prompt for a password; fail if one is needed. Useful in automation.
- `-b` / `--background`: run the command in the background.
- `-E` / `--preserve-env`: preserve the caller's environment, which can be a security risk.
- `-H` / `--set-home`: set HOME to the target user's home directory.
- `--` : end option parsing before the command.
- `sudoedit FILE` edits a file as the caller but with elevated write access, often with tighter policy than a full shell.

Arguments. The command and its arguments to execute.

Privileges. The caller must be listed in sudoers, typically through membership in `sudo` or `wheel`. Authentication normally requires the caller's own password.

Expected output (illustrative). A privilege listing looks like:

```text
User student2 may run the following commands on lab-vm:
    (ALL : ALL) ALL
```

This account can run any command as any user, equivalent to full administrative access. A denial looks like:

```text
student2 is not in the sudoers file. This incident will be reported.
```

Practical examples.

```bash
sudo whoami
sudo -u student2 id
sudo -i
sudo -l
sudo systemctl status ssh
sudoedit /etc/ssh/sshd_config
sudo -n true
```

Use `sudo -l` to understand what you are allowed to do before assuming a command will work. Prefer running the specific command over opening a full root shell.

Common errors.

- `user is not in the sudoers file`: the account lacks permission. Add it with `usermod -aG sudo user` on Debian or `wheel` on Red Hat, using an existing administrative account.
- Password prompt not accepting input: sudo reads from the terminal, not standard input. Use a real terminal or configure NOPASSWD only where justified.
- `sudo: command not found` for a program: the command may be in a directory not on the secure PATH defined in sudoers. Use its full path.
- Forgetting that environment variables are reset: `-E` preserves them but may be blocked by policy. This matters for proxy settings and language variables.
- Leaving a root shell open: close it with `exit` when done.

Security implications. sudo is a privilege boundary and a major audit point. Rules in `/etc/sudoers` should grant the minimum necessary commands; granting `ALL` is common but broad. Because sudo logs commands, it supports accountability and incident investigation; `su` does not log the commands run after the switch. Attackers seek sudo misconfigurations such as NOPASSWD entries for powerful binaries, wildcard rules, or writable scripts invoked by sudo. Defenders should review sudoers regularly, use `visudo` to validate syntax, and monitor sudo logs for unusual commands. Never place passwords in sudoers or command lines.

Verification. Confirm privileges with `sudo -l`. Check the effective user with `sudo whoami`. Review authentication logs with `journalctl -t sudo` or `/var/log/auth.log` to confirm commands were recorded. Validate sudoers syntax with `visudo -c` after edits.

Related commands. `su` for direct account switching. `visudo` for safely editing sudoers. `sudoedit` for controlled file edits. `runuser` for scripted switching. `/etc/sudoers` and files in `/etc/sudoers.d/` are the policy sources.

Implementation differences. GNU/Linux sudo is a widely used open-source tool with the options listed. BSD systems also ship sudo, with largely compatible syntax but different default PATH and group (`wheel`). BusyBox does not include sudo. Version differences affect options such as `--remove-timestamp` and the handling of `-E`. Always use `visudo` to edit policy, because it checks syntax before saving.

---

## newgrp

Purpose. `newgrp` changes the current process's primary group to another group the user belongs to. The change lasts for the new shell that `newgrp` starts; exiting returns to the previous group. It was more important in the past when group passwords and shared group directories were common, but it is still useful for understanding primary versus supplementary groups.

Syntax.

```text
newgrp [-] [GROUP]
```

Important options.

- `-` / `-l`: provide a login-like environment when starting the new shell.
- `GROUP`: the target group. With no argument, `newgrp` starts a subshell with the original primary group restored.

Arguments. An optional group name.

Privileges. The user must be a member of the target group, or know its group password on systems that still use them.

Expected output (illustrative). `newgrp` starts a new shell, so there is no distinct output. Verify with:

```text
uid=1000(student) gid=100(users) groups=100(users),27(sudo)
```

The `gid` field shows the new primary group.

Practical examples.

```bash
groups
newgrp users
id
exit
newgrp - labteam
```

Common errors.

- `newgrp: failed to set gid`: you are not a member of the group. Check with `groups`.
- Changes disappear after `exit`: `newgrp` starts a subshell; the change does not affect the parent. This is expected.
- Files created after `newgrp` have a different group: that is the point of the command, but it can surprise users who forget they are in the subshell.

Security implications. Changing the primary group affects which group owns newly created files, which can grant or deny access to shared directories. Using `newgrp` to join a privileged group requires membership, so it does not bypass access control, but a misconfigured setgid directory combined with a group change can expose files. In modern practice, supplementary group membership and setgid directories make `newgrp` rarely necessary.

Verification. Run `id` or `groups` inside the new shell to confirm the primary GID changed, then `exit` and confirm it reverted. Check the group ownership of a test file created in the subshell with `ls -l`.

Related commands. `id` and `groups` for group membership. `usermod -aG` and `gpasswd -a` for granting membership. `sg` runs a single command with a different group. `chgrp` changes a file's group.

Implementation differences. POSIX specifies `newgrp` with `-` and an optional group. GNU/Linux and BSD implementations behave similarly. BusyBox includes `newgrp` in some builds. Group password prompts are a legacy feature that most modern systems do not use.

---

## Cross-cutting notes for this group

Order of operations. Create the group if needed, create the account with the right shell and home, set a password, adjust group memberships, then set ageing and expiry. Verify after each step with `id`, `getent`, and `passwd -S`.

Use the right tool for automation. `useradd`, `usermod`, `groupadd`, and `gpasswd` are predictable in scripts. `adduser` is interactive and distribution-specific. Always add `-a` when appending group membership.

Preserve evidence and access. When responding to an incident, lock and investigate before deleting an account. Deleting a home directory destroys SSH keys, history, and other evidence. Work from a snapshot in labs.

Cleanup. Delete test accounts and groups at the end of an exercise with `userdel` and `groupdel`, and search for orphaned files with `find / -uid OLDUID`. Confirm no test account retains sudo membership.

## Related commands

- [[Identity-id-whoami-who-w-groups]] for verifying the identity you created.
- [[Permission-Commands]] for the access controls that users and groups drive.
- [[Service-Commands]] for service accounts and the systemd units that run as them.
- [[Permission-Commands]] for the access checks driven by the accounts and groups you create here.

## References

- [Linux man-pages: useradd(8)](https://man7.org/linux/man-pages/man8/useradd.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux man-pages: usermod(8)](https://man7.org/linux/man-pages/man8/usermod.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux man-pages: groupadd(8)](https://man7.org/linux/man-pages/man8/groupadd.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux man-pages: passwd(1)](https://man7.org/linux/man-pages/man1/passwd.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux man-pages: chage(1)](https://man7.org/linux/man-pages/man1/chage.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [sudoers(5) manual page](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux man-pages: passwd(5)](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [CISA Guidance: Least Privilege](https://www.cisa.gov/) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-25.
- [BusyBox command list](https://busybox.net/downloads/BusyBox.html) — BusyBox Project, current. Accessed 2026-11-25.
