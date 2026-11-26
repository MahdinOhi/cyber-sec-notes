---
title: Credential and Secret Exposure
aliases:
  - Credential and Secret Exposure PE
  - Local Secret Discovery Analysis
tags:
  - penetration-testing
  - privilege-escalation
  - secrets
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# Credential and Secret Exposure

> [!info]+ Key idea
>
> A secret exposed to a lower privileged identity can become a privilege boundary crossing when it belongs to a stronger account. Analysis identifies where secrets may be stored and who can read them. It does not harvest real credentials or use them beyond the authorized lab.

> [!warning]+ Authorization boundary
>
> Work only with fictional lab credentials. Do not collect real passwords, tokens, keys, or personal data. Do not use a discovered secret against any system outside the lab. Follow the credential handling rules of the engagement.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, paths, and output shapes are illustrative and were not executed on a live host.

This note covers one of the most sensitive parts of privilege escalation. A secret is any value that grants authority: a password, an application token, an API key, an SSH private key, a certificate private key, or a session ticket. If such a value is stored where a standard user can read it, the user may gain the authority associated with it. That is a real boundary failure. At the same time, a tester must not turn analysis into bulk credential collection. The method here is to identify exposure, confirm read access with a lab-only placeholder, and report the location and owner. [[User-and-Group-Enumeration-PE]] covers the identities involved; [[Linux-Privilege-Model]] and [[Windows-Security-Token-Model]] explain why a secret changes the effective context.

## 1. Fundamentals

### What counts as a secret

A secret is a value intended to authenticate or authorize. Passwords and passphrases are the familiar case. Tokens and API keys authenticate applications. Private keys authenticate systems and users. Session identifiers and cookies authenticate a browser session. Configuration files often contain connection strings that embed credentials. A tester should treat all of these as sensitive even when the lab values are fictional.

A related category is configuration that reveals structure rather than a secret. A file that names an internal host or a service account is not a credential, but it can help an attacker. Report it as information exposure with lower confidence.

### Why secrets appear in unexpected places

Applications need credentials to start. Developers sometimes place them in configuration files for convenience. Deployment tools inject them as environment variables. Shell history records commands that contained them. Backup jobs copy configuration into secondary locations. Container images include build-time variables. Process command lines may include a password option. Each of these locations has a different permission model, and the intersection of a readable location with a privileged secret is the finding.

### The boundary that matters

A secret exposure becomes escalation only when the secret belongs to a stronger identity than the reader. A standard user reading another standard user's placeholder file is a horizontal exposure. A standard user reading a root service's token is a vertical exposure. The report must state the owner of the secret and the authority it grants. Without that context, a secret finding is incomplete.

### Safe handling rules

Use fictional values in every lab. Do not print a real secret to a shared terminal. Do not copy secret material into the report. Do not store a discovered value in the evidence folder; store the path, owner, mode, and a statement that a placeholder was readable. If a real secret is encountered unexpectedly, stop, do not use it, and notify the engagement lead according to the data handling rules. The `Rules-of-Engagement/` directory in this domain covers credential handling at the process level.

## 2. Core theory

### Where secrets live on Linux

Common locations include configuration files under `/etc`, application configuration under `/opt` or `/srv`, environment variables visible in `/proc/<pid>/environ`, shell history files, SSH key directories, and process command lines visible in `/proc/<pid>/cmdline`. Some programs write credentials to log files. Container environments store variables that may include tokens. The tester uses read-only checks to determine whether a location is readable by the current identity. Reading the content of a real secret is not required to prove exposure; a placeholder in the lab serves the same purpose.

### Where secrets live on Windows

Common locations include registry values, environment variables, service configuration, PowerShell history, saved credential stores, application configuration files, and browser or client configuration files. Windows protects some stores with the Data Protection API, which ties decryption to a user or machine context. A tester can identify that a protected store exists without extracting its plaintext. Seatbelt and WinPEAS report many of these locations; [[WinPEAS-and-Seatbelt]] explains interpretation.

### Environment variables and /proc

On Linux, `/proc/<pid>/environ` shows a process's initial environment. Access is restricted by permissions and by kernel settings. A process running as the same user can often read its own environment and that of sibling processes. A privileged process's environment may be readable if the kernel allows it. The environment may contain tokens passed at launch. A tester records whether the file is readable, not the token value. Environment handling in sudo is covered in [[Sudo-Misconfigurations]].

### Process command lines

`/proc/<pid>/cmdline` on Linux and `Get-CimInstance Win32_Process` on Windows show command lines. A command line that embeds a password or token is exposed to any user permitted to read process details. This is a configuration flaw in the application, not a weakness in the operating system. A lab demonstration uses a placeholder string. Detection can watch for command lines containing sensitive keywords.

### Secret rotation and revocation

A secret that has been exposed must be rotated, not merely deleted. A tester recommends rotation and revocation as part of remediation. In a lab, the owner rotates the fictional value and confirms the old placeholder no longer works. This connects the finding to operational practice rather than file permissions alone.

## 3. Technical internals

### Read-only exposure checks on Linux

```bash
# Illustrative commands. NOT_TESTED on a live host.
ls -la /home/lab_user/.ssh
find / -xdev \( -name "*.conf" -o -name "*.env" \) -perm -0004 2>/dev/null | head -n 40
cat /proc/self/environ | tr '\0' '\n'
ps -eo user,pid,args | grep -i "pass\|token\|key" | head -n 20
```

The first command lists key directory permissions. The `find` command searches for configuration files readable by others. The `tr` command turns the null-separated environment into lines. The `ps` command looks for sensitive keywords in command lines. Expected output is paths, variable names, and process lines. Interpretation asks for each result who owns the secret and what authority it grants. Do not report a path alone. Common errors include permission-denied messages and long output that needs filtering. Limitations include kernel restrictions on reading other processes' environment and command lines.

### Read-only exposure checks on Windows

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-ChildItem Env: | Select-Object Name
Get-CimInstance Win32_Process | Where-Object { $_.CommandLine -match "pass|token|key" } | Select-Object ProcessId,Name
Get-ItemProperty -Path "HKLM:\SOFTWARE\LabApp" -ErrorAction SilentlyContinue
Get-History | Select-Object -Last 10
```

These commands list environment variable names, processes with sensitive command-line keywords, a lab registry key, and recent PowerShell history. Expected output is names and values in the lab. Interpretation focuses on ownership and authority. Common errors include access denied without elevation and an empty history for a fresh session. Limitations include credential stores that appear as protected blobs and cannot be meaningfully interpreted without a decryption context; record their presence without extracting them.

### Safe lab demonstration

The lab contains a fictional token in a configuration file owned by a root service but readable by others. The tester records the path, owner, mode, and the fact that the placeholder is readable. The tester does not use the token against any service. The finding states that a standard user can read a credential associated with a root service. Remediation sets mode 0600 and moves the token to a protected store. Verification confirms the file is no longer readable. A second lab case places a fictional token in an environment variable of a process. The tester records that `/proc/<pid>/environ` is readable and stops.

## 4. Practical implementation

### Lab preparation

Use a disposable Linux or Windows virtual machine. Create fictional accounts and fictional placeholder values only. Snapshot the machine. Define in the lab notebook which paths may be examined and that no credential will be used for authentication. Store no real personal data.

### Step-by-step workflow

1. Record identity and authorization.
2. Enumerate secrets by location class, not by bulk search of the whole disk.
3. For each candidate, record path, owner, mode, and reader identity.
4. Confirm readability with a placeholder only.
5. Determine the authority associated with the secret.
6. Classify as horizontal or vertical exposure.
7. Record evidence without copying secret values.
8. Recommend rotation, relocation, and permission changes.
9. Restore the snapshot and rotate lab placeholders.

### Expected output and interpretation

Expected output is a list of locations and permission facts. A finding requires a readable secret associated with a stronger identity. A configuration file with a placeholder but no associated authority is not a finding. A protected store that exists but cannot be read is a positive control, not a weakness. Interpretation must consider group membership: a file readable by a group that includes the current user is exposed.

### Common errors

- Printing a real secret into the report or terminal history.
- Treating the presence of a credential file as proof of exposure without checking permissions.
- Using a discovered credential to log in somewhere else.
- Ignoring rotation and recommending only a permission change.
- Reporting environment variable names as secrets without confirming values exist.

## 5. Advanced practice

### Extended theory: secret stores and protection boundaries

Operating systems provide protected stores. Windows uses the Data Protection API to encrypt secrets under a user or machine key. Linux systems may use keyrings, credential helpers, or hardware-backed stores. These controls move the secret behind an access check rather than a file permission. A tester identifies the store and the access conditions. If a process can call the store's API under a user context, that is a different finding from a readable file. Report the mechanism, not just the path.

### Extended workshop: three lab cases

Case one: a root service configuration file has mode 0644 and contains a fictional token. A standard user can read it. Vertical exposure. Remediation: mode 0600, root ownership, and rotation of the fictional token.

Case two: a shell history file in a standard user's home directory contains a fictional password for another standard user. Horizontal exposure. Remediation: restrict home directory permissions, avoid passwords on command lines, and rotate the fictional value.

Case three: a container environment variable contains a fictional API key. The container runs with a broad environment and a mount that exposes the variable to a sidecar. Exposure depends on namespace boundaries. [[Container-Privilege-Boundaries]] covers the runtime view. Remediation uses a secrets manager and narrow environment injection.

### Extended workshop: practice questions

1. Explain when a readable secret becomes a privilege escalation finding.
2. Identify three file locations on the lab host that could contain secrets and state their permissions.
3. Explain why `/proc/<pid>/environ` access is an environment-dependent result.
4. Describe how a command line can leak a secret and how to detect it.
5. State why rotation is part of remediation.
6. Describe how you would record exposure without storing the secret value.

## Extended reference: location classes in detail

### Configuration files

Configuration files are the most common location because applications need startup values. A file under `/etc` is usually root-owned with mode 0644, which means readable by all users. That is acceptable for most configuration but not for embedded credentials. A file under an application directory such as `/opt/labapp/config` may be owned by a service account. If the service account is not a login account, permission errors are easy to overlook. A tester records the owner and the groups that can read the file. On Windows, application configuration may live in `ProgramData`, in a user roaming profile, or in registry values. Each has a different default access control list.

### Environment variables

Environment variables are convenient for deployment because a orchestration tool can inject them at launch. They are also visible to the process itself and sometimes to other processes. A tester records variable names and whether the process environment file is readable. The value itself should be a lab placeholder. The key question is whether a user who should not hold the authority can observe the variable. When the answer is yes, the finding is exposure regardless of how the variable was injected.

### Shell and command history

Interactive shells record commands in history files. A command that includes a password or token writes the secret to disk in plaintext. The file is usually owned by the user with mode 0600, so the exposure is horizontal rather than vertical. A tester can identify the presence of sensitive patterns without printing real values. Remediation includes history cleanup, but the stronger fix is to stop passing secrets on command lines. Application logs can have the same problem and are often readable by a broader group.

### Process command lines

A process command line is visible through `/proc/<pid>/cmdline` on Linux and through CIM queries on Windows. Some systems restrict this to the same user. A process running as a service account may be readable by an administrator, which is expected. A process running as root with a token in its arguments may be readable by a standard user if the kernel permits it. The tester records the observed readability. Detection can watch for command lines containing keywords associated with secrets.

### Protected stores

Protected stores move the secret behind an access check. Windows credential stores use encryption tied to a user or machine. Linux keyrings and credential helpers provide similar functions. A tester identifies the store and the access condition. The presence of a protected store is a positive control. A tester should not attempt to extract material from a real protected store. In a lab, the owner can supply a fictional value for verification.

### Hidden exposure in backups and images

Backup jobs copy configuration into secondary locations. Those copies may have weaker permissions than the originals. Container images can include build-time variables that persist in image layers. A tester reviewing a lab image checks image history and environment settings. The finding names the secondary location as the root cause, because fixing only the primary file leaves the exposure in place.

## Extended practice: lab questions and reporting

### Practice questions

1. Explain why a readable credential file is a finding only when the secret belongs to a stronger identity.
2. Identify one configuration file on the lab host that contains a fictional secret and record its owner and mode.
3. Explain how a command line can expose a secret to another user.
4. Describe the difference between a plain file secret and a protected store.
5. State why rotation is required even after permissions are fixed.
6. Explain how you would record exposure without storing the secret value in evidence.

### Reporting checklist

A credential exposure finding needs the exact location, the owner, the readers, the associated identity and authority, the observed readability using a placeholder, the classification as horizontal or vertical, and the remediation steps including rotation. State that no real credential was used or stored. If the exposure was found in a backup or image layer, name that location. If the value was protected and unreadable, record it as a positive control rather than a weakness.

### Troubleshooting table

| Observation | Likely explanation | Safe action |
|---|---|---|
| File readable but value unknown | Placeholder present | Record exposure without reading real data |
| Environment file unreadable | Kernel restriction | Record the restriction |
| Protected store found | Expected protection | Record as positive control |
| History file empty | Fresh session | Note the limitation |
| Real secret encountered | Unexpected lab data | Stop and notify the lead |

## Detection

Detection focuses on access to secret locations and on use of secrets outside normal patterns. Signals include a standard user reading a root-owned configuration file, a process command line containing sensitive keywords, repeated access to credential stores, and a new file created in a sensitive directory. File access auditing and endpoint telemetry can provide these signals. Correlate with the account's normal behavior. A backup agent reading configuration is normal. A user shell reading the same file is notable. Central logging prevents local tampering. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Keep secrets out of files and command lines where practical. Use a secrets manager or protected store. Set strict ownership and modes on any file that must hold a secret. Avoid passing secrets in environment variables visible to other processes. Rotate and revoke exposed values. Restrict access to credential stores through policy. Remove secrets from shell history and application logs. Review container environment injection. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Rotate all fictional lab values. Delete placeholder files created for the exercise. Restore permissions from the snapshot. Confirm that no secret value was stored in the evidence folder or shell history. Keep only path and permission evidence. Report any accidental exposure of real data immediately.

## Summary

A secret exposed to a weaker identity is a privilege boundary failure when it belongs to a stronger one. Identify locations, check permissions, confirm readability with lab placeholders, and report ownership and authority. Never harvest or use real credentials. Remediation combines permission changes, relocation to protected stores, and rotation.

## References

- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [environ(7) — Linux manual page](https://man7.org/linux/man-pages/man7/environ.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [Data Protection API — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/data-protection-api) — Microsoft. Accessed 2026-11-26.
- [Get-CimInstance — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance) — Microsoft. Accessed 2026-11-26.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Seatbelt — GhostPack](https://github.com/GhostPack/Seatbelt) — GhostPack contributors. Current master. Accessed 2026-11-26.
