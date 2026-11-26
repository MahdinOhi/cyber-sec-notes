---
title: Sudo Misconfigurations
aliases:
  - Sudo Misconfiguration Analysis
  - sudoers Policy Review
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

# Sudo Misconfigurations

> [!info]+ Key idea
>
> sudo delegates specific commands to specific users. A policy error appears when the permitted command can be redirected to perform a different action, or when the policy grants more authority than the user needs.

> [!warning]+ Authorization boundary
>
> Review sudo policies only in an authorized lab. Do not use a delegated command to read real protected files, change real accounts, or affect systems outside the lab. Do not remove or alter production sudoers files.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, policy lines, and output shapes are illustrative and were not executed on a live host.

sudo is a controlled delegation tool. It lets an administrator grant a user the right to run a command as another identity, usually root, with authentication and logging. A well-written policy is one of the better privilege controls on Linux. A poorly written policy is one of the most reliable escalation paths, because the system has already agreed to run something with elevated rights. This note explains sudoers policy structure, the read-only review process with `sudo -l`, the classes of policy error, and a safe lab demonstration using a harmless script. [[Linux-Privilege-Model]] explains the identity transition; [[SUID-and-SGID-PE]] covers the related delegation mechanism.

## 1. Fundamentals

### What sudo does

When a user runs sudo, the sudo process checks its policy, authenticates the user if required, and executes the requested command with the target identity. The policy lives in `/etc/sudoers` and in files under `/etc/sudoers.d/`. The recommended way to edit it is `visudo`, which checks syntax before saving. A syntax error can lock administrators out of a host, so direct editing is risky.

A policy entry states who may run what, on which host, as which target user, and whether a password is required. A typical illustrative entry grants a named user the right to run a specific backup command as root without a password. The intent is narrow. The question a tester asks is whether the command can be used for anything beyond that intent.

### Why sudo policies fail

A sudo policy fails in three common ways. First, the permitted command has a feature that can run another command or write an arbitrary file. Second, the policy uses a wildcard that matches more than intended. Third, the policy grants a broad command such as an interpreter or a package manager. In all three cases the kernel is behaving correctly. The delegation was too broad.

A related failure is an overly broad target specification. A rule that allows running a command as any user may permit becoming root even when the intent was another service account. Another failure is a weak authentication setting: `NOPASSWD` removes the password challenge entirely. That is sometimes intentional for automation, but it should be limited to a narrow command.

### sudo -l as the primary check

The command `sudo -l` lists the entries that apply to the current user. If a password is required, the command prompts before listing. In a lab the tester knows the lab password and can answer. In an assessment the rules of engagement state whether credential use is permitted. A refusal to provide a password is a limitation, not a finding. The output shows exact command paths and options, which is what the tester needs.

## 2. Core theory

### sudoers entry structure

An illustrative entry has this shape:

```text
lab_user ALL=(root) NOPASSWD: /usr/local/sbin/lab_backup
```

The first field names the user. `ALL` before the equals sign names hosts. The parenthesized field names the target user or users. `NOPASSWD` removes the password requirement. The final field lists permitted commands with absolute paths. A tester reads each field and asks whether it is narrower than needed. Absolute paths matter because a relative command name would be resolved through the caller's `PATH`, which is [[PATH-Hijacking]].

Command lists can include option patterns. A wildcard at the end of an argument list may allow unexpected arguments. A rule that permits an editor or a pager is risky because those tools can invoke other commands from inside their interface. A rule that permits a shell interpreter is equivalent to granting a root shell. The tester verifies behavior in the lab rather than relying on a list of dangerous command names.

### Defaults and environment handling

The sudoers file can set Defaults entries that change behavior. Some preserve user environment variables, some define a secure path, and some control whether environment variables are reset. Environment handling matters because a delegated program may read a variable that influences what it does. A secure `PATH` default reduces the risk of path hijacking. A permissive setting can reintroduce it.

### Authentication and timestamps

sudo caches authentication for a short period. A user who authenticates once may run further sudo commands without re-entering a password. The timeout is policy-controlled. A tester should not treat a second silent sudo as proof of `NOPASSWD`. Check the policy output instead. This distinction prevents a false finding.

### Logging and accountability

sudo logs successful and failed attempts, usually through the system logging service. Good logging is part of the control's value. A policy that permits a broad command is worse when logs are not centralized, because the action cannot be attributed later. Detection guidance appears in [[Privilege-Escalation-Detection]].

### Relationship to other mechanisms

sudo is one of several ways Linux delegates authority. SUID bits delegate at execution, capabilities grant specific powers, and services run continuously under an identity. A hardened host uses sudo for interactive administration, removes unnecessary SUID bits, and restricts service rights. [[Mitigation-and-Hardening-PE]] compares these choices.

## 3. Technical internals

### Reading the policy

Illustrative lab commands:

```bash
# Illustrative commands. NOT_TESTED on a live host.
sudo -l
sudo -l -U lab_user
grep -R "NOPASSWD" /etc/sudoers /etc/sudoers.d/ 2>/dev/null
sudo -V
```

`sudo -l` prints entries for the current user. `-U` lists entries for another user and normally requires elevation. The `grep` search finds passwordless entries in policy files; reading those files may require root. `sudo -V` prints version and compiled defaults. Expected output of `sudo -l` is a block of policy lines and a warning about password logging. Interpretation focuses on exact command paths, wildcards, target users, and password settings.

Common errors include a password prompt that cannot be answered, a message that the user is not in the sudoers file, and a difference between policy files and effective policy caused by include order. Limitations include directory-backed sudoers in some environments and policies generated by management tools. Record the source of each entry when possible.

### Command classes that deserve review

Rather than memorizing a list of exploits, classify permitted commands by capability.

- Interpreters and shells. A permitted interpreter can run arbitrary code by design.
- Editors and pagers. These often allow launching another command from their interface.
- Package managers. Many support plugins, scripts, or options that execute commands.
- Archive and compression tools. Some support filters or external programs.
- Network clients. Some can read or write local files as part of their function.
- Service control utilities. These can start processes with elevated identity.
- Scripts owned by another user. The script itself may read writable configuration.

For each class, ask what the tool can do with arguments and environment. Then confirm in the lab with the smallest harmless proof. Do not assume that a permitted command is safe because its name looks administrative.

### Safe lab demonstration

The lab policy grants a standard user one harmless command with `NOPASSWD`. The command is a lab script that writes a marker file to a root-owned directory. The script ignores all arguments and accepts no configuration path.

```bash
# Illustrative lab-only script. NOT_TESTED.
#!/bin/sh
# /usr/local/sbin/lab_backup - lab-only harmless demonstration
/usr/bin/touch /var/tmp/lab-sudo-marker
exit 0
```

The administrator installs it with root ownership and mode 0755, then adds a policy entry:

```text
# Illustrative sudoers entry. Lab only.
lab_user ALL=(root) NOPASSWD: /usr/local/sbin/lab_backup
```

The standard user runs `sudo -l` and then the permitted command. Expected output is a policy line followed by successful creation of a root-owned marker. Interpretation: sudo ran the command as root because the policy allowed it, and the command performed exactly its intended function. This demonstrates delegation, not a flaw. To demonstrate a policy error safely, the lab owner adds a second version of the script that reads a configuration path from a writable directory. The tester then shows that the configuration choice changes the root action. The marker remains harmless.

### Wildcard and argument analysis

A policy may permit a command with a wildcard argument. The tester compares the intended argument space with the actual argument space. If the wildcard matches a path the user controls, the delegated program may read or write that path as root. The safe proof uses a marker file at a lab path. Do not use real configuration files. Record the exact policy line and the argument used.

## 4. Practical implementation

### Lab preparation

Use a disposable Linux virtual machine with sudo installed. Create a fictional standard user. Snapshot the machine. Choose one harmless command for the demonstration and one deliberately over-broad lab command. Define in the lab notebook which policy changes are permitted. Never edit sudoers with a text editor directly; use `visudo` in the lab.

### Step-by-step workflow

1. Record identity with `whoami` and `id`.
2. Run `sudo -l` and save the output.
3. Record the sudo version with `sudo -V`.
4. Read the relevant policy files if permitted.
5. For each entry, classify the permitted command using the classes above.
6. Form a hypothesis about which entry grants more authority than intended.
7. Validate with a marker file and no real data.
8. Record identity before and after, the policy line, and the marker metadata.
9. Restore the snapshot.

### Expected output and interpretation

Expected output is a concise policy list. A narrow entry such as a single fixed script with no arguments is a legitimate delegation. A `NOPASSWD` entry for a general-purpose tool is a candidate. The finding must name the exact line, the reason it is too broad, and the demonstrated effect. A candidate that cannot be exercised because a password is unavailable is recorded as unverified.

### Common errors

- Treating cached authentication as `NOPASSWD`. Check the policy line.
- Ignoring include files under `/etc/sudoers.d/`. A policy can be spread across several files.
- Assuming all entries run as root. Read the parenthesized target field.
- Forgetting that a permitted command path may be a symbolic link. Check the target in the lab.
- Reporting a command as dangerous without showing the specific feature that makes it so.

## 5. Advanced practice

### Policy review as a code review

Treat a sudoers file like code. Read defaults, then user specifications, then command aliases. Check that aliases do not include more commands than their names suggest. Check that a command alias used in several rules is not broader than the narrowest rule needs. This method finds issues that a simple `grep NOPASSWD` misses.

### Chaining with writable configuration

A permitted script that reads a world-writable configuration file combines sudo with [[Permission-Misconfigurations]]. Two links exist: the delegation and the writable input. Remediation can fix either. Prefer fixing the input permission because it also protects other consumers, and narrow the sudo rule as a second control.

### Automation with enumeration scripts

LinPEAS and Linux Smart Enumeration report sudo entries and highlight passwordless rules. [[LinPEAS-and-Linux-Smart-Enumeration]] explains the interpretation. A script cannot judge whether a permitted command is safe. Manual review is required.

### Practice questions for the lab

1. Run `sudo -l` and list every entry with its target user and password setting.
2. Explain why a `NOPASSWD` entry for a fixed script is less risky than one for an interpreter.
3. Find an entry with a wildcard and describe the argument space it permits.
4. Show that cached authentication is different from a passwordless rule.
5. Demonstrate with a marker that a delegated script reading writable configuration can be redirected.
6. Describe how you would verify that a narrowed rule still supports the legitimate workflow.

## Extended policy analysis

### Command aliases and their hidden breadth

Larger sudoers files define command aliases. An alias is a named set of commands that can be reused in several rules. The name may suggest a narrow purpose, such as `BACKUP_CMDS`, while the definition includes a general-purpose archiver with broad options. A tester must read the definition, not the name. In a lab, copy the alias definitions into the worksheet and expand each one into its individual commands. Then apply the command class table from section 3 to each expanded command. This is the same habit a code reviewer uses when following an import: resolve the name before judging it.

### Host specifications and target users

The host field in a policy entry is often `ALL` on a single machine. In a fleet managed by a configuration tool, an entry may apply across many hosts with different local users. A rule that is harmless on one host may be broad on another because a different command version is installed. Record the hostname and distribution when documenting a sudo finding, and state that the policy was evaluated on that host only. The target user field is equally important. A rule written as `(ALL)` permits running as any account, including root. A rule written as `(serviceacct)` does not grant root unless that account is root-equivalent.

### Environment preservation and secure path

sudo normally resets the environment to a known state. Some policies use `env_keep` to preserve selected variables, and some disable that reset. A delegated program that reads a preserved variable may use it to choose a file or command. This is a form of [[PATH-Hijacking]] when the variable is `PATH`, and a form of [[Credential-and-Secret-Exposure]] when the variable holds a token. The safe check is to read the Defaults lines and note which variables survive. In the lab, print the variable from inside the harmless script before and after a sudo call to confirm the policy behavior.

### Interpreting an empty or restricted listing

A `sudo -l` result can be empty, can show only a warning, or can be denied. Each case has a different meaning. An empty list means the user has no entries. A warning about password logging is normal on many distributions. A denial means the policy forbids listing or the user is not configured. None of these results prove that sudo is absent or broken. Record the exact output and the sudo version. A restricted listing may still permit commands through a group entry; check group membership as described in [[User-and-Group-Enumeration-PE]].

### Troubleshooting common lab problems

A lab demonstration may fail for reasons unrelated to the policy. The command path may not exist on that distribution. The script may lack an execute bit. The target directory may not be writable by root because it is on a read-only mount. A mandatory access control policy may deny the marker creation. The user's session may be stale after a group change. Work through these causes in order and record the one that applies. A failed demonstration with a clear cause is a better lab result than a guessed success.

### Comparing sudo with set-user-ID and capabilities

All three mechanisms delegate authority. set-user-ID delegates the full identity of a file owner and applies to any caller. Capabilities delegate a specific kernel power. sudo delegates a specific command to a specific user with logging and optional authentication. From a hardening view, sudo is usually preferable because it is auditable and narrow. From a tester view, all three require the same question: can the caller influence what the privileged component does? That question is the common thread across [[SUID-and-SGID-PE]], [[Linux-Capabilities-PE]], and this note.

### Recording the finding

A sudo finding needs five elements: the exact policy line, the effective identity it grants, the feature that makes it broader than intended, the harmless demonstration result, and a narrowed replacement policy. Without the fifth element the finding is incomplete. Suggest a replacement that preserves the legitimate workflow, then test it in the lab. For example, replace a wildcard with the exact command, replace an editor with a dedicated script, and move any input file into a root-owned directory.

## Detection

Watch for execution of sudo with commands that differ from the normal administrative set, sudo from an unusual parent process, failed sudo attempts against sensitive commands, and changes to sudoers files. sudo logging already records attempts; central collection makes the records reliable. A rule that alerts on every sudo use will be noisy. A rule that alerts on a delegated command invoked by an unexpected account or from a user-writable working directory is much better. Correlate with file creation events for marker-like files. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Grant the smallest command scope that works. Use absolute paths. Avoid wildcards. Avoid permitting interpreters, editors, and package managers for interactive users. Use `NOPASSWD` only for narrowly scoped automation commands with protected inputs. Keep configuration files readable only by root where possible. Use `visudo` and version control for policy changes. Review policies after software installations, because installers may add entries. Centralize sudo logs. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Restore sudoers files from the snapshot using `visudo`. Delete marker files and lab scripts. Confirm that the standard user has exactly the original policy. Remove saved policy output from shared locations. Keep only approved evidence. Report any unreverted change immediately.

## Summary

sudo policies are strong when narrow and dangerous when broad. Read them with `sudo -l`, classify each permitted command by what it can do, and validate only with harmless lab markers. Record the exact policy line, the target user, the password setting, and the observed effect.

## References

- [sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/) — sudo project. Accessed 2026-11-26.
- [sudo manual](https://www.sudo.ws/docs/man/sudo.man/) — sudo project. Accessed 2026-11-26.
- [visudo manual](https://www.sudo.ws/docs/man/visudo.man/) — sudo project. Accessed 2026-11-26.
- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [find(1) — Linux manual page](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-26.
